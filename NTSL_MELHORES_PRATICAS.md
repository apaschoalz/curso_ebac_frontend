# NTSL - Guia de Melhores Práticas e Detecção de Abertura de Mercado

## 📚 Sobre NTSL (Nelogica Trading System Language)

NTSL é a linguagem de programação utilizada no **Editor de Estratégias** da Nelogica (Profit Chart, Vector e Black Arrow) para criar, testar e automatizar estratégias de trading.

## 🎯 Problema Resolvido

### Problema Original
A estratégia anterior enviava ordens logo no primeiro candle do dia, **sem verificar se o mercado havia saído do leilão**. Isso pode causar:
- Ordens enviadas durante o leilão de abertura
- Preços calculados com dados do leilão (não representativos)
- Execuções indesejadas ou falhas nas ordens

### Solução Implementada
A nova estratégia implementa **3 camadas de verificação**:

1. **Detecção de Volume**: Verifica se `Volume > 0` (durante o leilão, Volume = 0)
2. **Verificação de Horário**: Confirma que passou do horário de abertura (10:00 para B3)
3. **Volume Mínimo**: Garante que há atividade real no mercado (não apenas book)

## 🔍 Como Detectar Abertura de Mercado em NTSL

### 1. Detecção de Leilão vs. Mercado Aberto

```pascal
// Durante o LEILÃO: Volume = 0 (apenas book, sem negócios)
// Mercado ABERTO: Volume > 0 (negócios acontecendo)

if Volume > 0 then
begin
  // Mercado está aberto!
end;
```

**Fonte**: Segundo a documentação e fóruns NTSL, quando o primeiro tick com `Volume > 0` chega, o leilão terminou.

### 2. Verificação de Horário

```pascal
var
  iCurrentTime : Integer;

begin
  iCurrentTime := Time();  // Formato HHMM (exemplo: 1030 = 10:30)

  // B3 abre às 10:00 (1000 em formato HHMM)
  if iCurrentTime >= 1000 then
  begin
    // Horário de mercado aberto
  end;
end;
```

### 3. Detecção do Primeiro Candle do Dia

```pascal
var
  iLastDate : Integer;
  bFirstCandle : Boolean;

begin
  if Date <> iLastDate then
  begin
    iLastDate := Date;
    bFirstCandle := True;
  end;
end;
```

## 📊 Explicação Detalhada das Melhorias

### Variáveis Adicionadas

```pascal
bMarketOpen : Boolean;      // Flag para confirmar mercado aberto
iMinTime(1000);            // Parâmetro: horário mínimo em formato HHMM (1000 = 10:00)
iMinVolume(100);           // Parâmetro: volume mínimo para confirmar
```

### Lógica de Detecção de Mercado Aberto

```pascal
if not bMarketOpen then
begin
  iCurrentTime := Time();      // Formato HHMM
  fCurrentVolume := Volume;

  // TRIPLA VERIFICAÇÃO:
  // 1. Volume > 0 (saiu do leilão)
  // 2. Horário >= 10:00 (1000 em formato HHMM)
  // 3. Volume >= mínimo configurado
  if (fCurrentVolume > 0) and (iCurrentTime >= iMinTime) and (fCurrentVolume >= iMinVolume) then
  begin
    bMarketOpen := True;  // ✅ MERCADO CONFIRMADO COMO ABERTO
  end;
end;
```

### Fluxo de Execução Melhorado

```
┌─────────────────────────────────────────┐
│ 1. Novo Dia Detectado (Date <> iLastDate)│
│    → Reset: bPricesCalculated = False   │
│    → Reset: bMarketOpen = False         │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│ 2. Verificação de Mercado Aberto        │
│    → Volume > 0?                        │
│    → Horário >= 10:00?                  │
│    → Volume >= mínimo?                  │
│    ✅ SIM → bMarketOpen = True          │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│ 3. Cálculo de Preços (UMA VEZ)          │
│    → bMarketOpen = True?                │
│    → bPricesCalculated = False?         │
│    → Position = 0?                      │
│    ✅ Calcula VWAP e fixa preços        │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│ 4. Envio de Ordens (A CADA BARRA)       │
│    → BuyLimit(fBuyPrice)                │
│    → SellShortLimit(fSellPrice)         │
│    (Mesmos preços mantidos o dia todo)  │
└─────────────────────────────────────────┘
```

## 📖 Funções NTSL Importantes

### Funções de Volume
- **`Volume`**: Retorna o volume do candle atual (0 durante leilão)
- **`VolInicial`**: Volume no início do período
- **`VolFinal`**: Volume no final do período

### Funções de Tempo
- **`Date()`**: Data atual no formato inteiro (AAAAMMDD - ex: 20250122)
- **`Time()`**: Horário atual no formato HHMM (ex: 1030 = 10:30, 1545 = 15:45)
- **`TimeExchange()`**: Horário no fuso da bolsa (formato HHMM)

**⚠️ IMPORTANTE**: As funções `Hour()` e `Minute()` **NÃO EXISTEM** em NTSL!
Use apenas `Time()` que retorna formato HHMM (exemplo: 1000 = 10:00)

### Funções de Ordem
- **`BuyLimit(Preco)`**: Ordem de compra limitada
- **`SellShortLimit(Preco)`**: Ordem de venda a descoberto limitada
- **`BuyStop(Preco)`**: Stop de compra
- **`SellShortStop(Preco)`**: Stop de venda

### Funções de Posição
- **`Position`**: Retorna a posição atual (0 = flat, >0 = comprado, <0 = vendido)
- **`IsBought`**: True se comprado
- **`IsSold`**: True se vendido

### Indicadores
- **`VWAP(Periodo)`**: Volume Weighted Average Price

## ⚙️ Parâmetros Configuráveis

A estratégia possui parâmetros `input` que podem ser ajustados sem alterar o código:

```pascal
fStandardDeviation(0.09)  // 0.09 = 9% de desvio do VWAP
iOffsetPoints(2)          // 2 pontos de offset das linhas
iMinTime(1000)            // Horário mínimo: 1000 = 10:00 (abertura B3)
iMinVolume(100)           // Volume mínimo para confirmar abertura
```

## 🎓 Melhores Práticas NTSL

### 1. **Sempre Verifique o Mercado Aberto**
```pascal
// ❌ ERRADO - Não verifica leilão
if Date <> iLastDate then
  SendOrder();

// ✅ CORRETO - Verifica leilão + horário
if bMarketOpen and bPricesCalculated then
  SendOrder();
```

### 2. **Use Flags de Controle**
```pascal
var
  bPricesCalculated : Boolean;  // Controla se preços já foram calculados
  bMarketOpen : Boolean;        // Controla se mercado está aberto
```

### 3. **Calcule Preços UMA ÚNICA VEZ**
```pascal
// Preços fixos para o dia inteiro
if not bPricesCalculated and bMarketOpen and (Position = 0) then
begin
  fBuyPrice := CalculatePrice();
  bPricesCalculated := True;  // Não recalcula mais!
end;
```

### 4. **Resete Flags no Novo Dia**
```pascal
if Date <> iLastDate then
begin
  iLastDate := Date;
  bPricesCalculated := False;  // Reseta para novo dia
  bMarketOpen := False;
end;
```

### 5. **Comente Seu Código**
```pascal
// NTSL suporta comentários:
// Comentário de linha única

{ Comentário
  de múltiplas
  linhas }
```

### 6. **Use Nomes Descritivos**
```pascal
// ❌ RUIM
var x, y, z : Float;

// ✅ BOM
var fBuyPrice, fSellPrice, fVWAP : Float;
```

## 📅 Horários do Mercado Brasileiro (B3)

| Período | Horário | Descrição |
|---------|---------|-----------|
| **Pré-abertura** | 09:45 - 10:00 | Call de abertura (leilão) - Volume = 0 |
| **Abertura** | 10:00 | Mercado abre - Volume > 0 |
| **Negociação** | 10:00 - 17:55 | Mercado regular |
| **Call de fechamento** | 17:55 - 18:00 | Leilão de fechamento |
| **After market** | 18:00 - 18:30 | Negociação após fechamento |

## 🔧 Troubleshooting

### Problema: Ordens não são enviadas
**Possíveis causas:**
1. `bMarketOpen = False` (mercado ainda em leilão)
2. `Volume = 0` (sem negócios)
3. `Time() < iMinTime` (antes do horário mínimo, exemplo: Time() = 0945 < 1000)
4. `Position <> 0` (já possui posição)

### Problema: Preços recalculam todo dia
**Solução:** Verifique se `bPricesCalculated` está sendo resetado corretamente no novo dia.

### Problema: Volume sempre 0 em backtest
**Causa:** Em backtesting, se usar dados bar-by-bar sem tick, Volume pode ser 0.
**Solução:** Use dados tick-by-tick ou ajuste a lógica para backtesting.

## 📚 Recursos e Referências

### Documentação Oficial
- [Manual NTSL (PDF)](https://downloadserver-cdn.nelogica.com.br/content/profit/manual_ntsl/ManualNTSL.pdf)
- [Documentação NTSL - Nelogica](https://ajuda.nelogica.com.br/hc/pt-br/articles/360046443212)

### Tutoriais e Exemplos
- [NeoTraderBot - Snippets de Localização Temporal](https://neotraderbot.com/docs/material-iniciantes/programando-estrategias/exemplos-de-codigos/snippets-localizacao-temporal/)
- [NeoTraderBot - Ordens e Administração](https://neotraderbot.com/docs/material-iniciantes/programando-estrategias/exemplos-de-codigos/ordens-administracao-trade/)
- [Melhores Práticas NTSL](https://neotraderbot.com/2022/11/06/melhores-praticas-para-escrever-sua-estrategia/)

### Comunidades
- [Fórum NTSL - NeoTraderBot](https://neotraderbot.com/community/forum-aberto/)
- [Ajuda Nelogica](https://ajuda.nelogica.com.br/)

## 🚀 Próximos Passos

1. **Testar em Backtest**: Execute a estratégia em dados históricos
2. **Testar em Paper Trading**: Simule em tempo real sem risco
3. **Ajustar Parâmetros**: Otimize os inputs conforme seu ativo
4. **Adicionar Stops**: Implemente stop loss/gain se necessário
5. **Monitorar Logs**: Acompanhe execução em produção

## ⚠️ Avisos Importantes

- 🔴 **Sempre teste em Paper Trading antes de operar real**
- 🔴 **Verifique se a corretora aceita ordens limite automatizadas**
- 🔴 **Monitore a estratégia durante as primeiras operações**
- 🔴 **Tenha um plano de contingência para falhas técnicas**

---

**Versão**: 1.0
**Data**: 2025-11-22
**Compatível com**: Profit Chart, Vector, Black Arrow (Nelogica)
