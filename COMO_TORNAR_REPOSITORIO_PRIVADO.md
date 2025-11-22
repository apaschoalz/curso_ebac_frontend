# 🔒 Como Tornar o Repositório Privado no GitHub

## 📋 Informações do Seu Repositório

- **Proprietário**: apaschoalz
- **Nome do Repositório**: curso_ebac_frontend
- **URL**: https://github.com/apaschoalz/curso_ebac_frontend

---

## 🚀 Método 1: Via Interface Web do GitHub (RECOMENDADO)

### Passo a Passo Completo:

#### 1. Acesse o Repositório
Vá para: **https://github.com/apaschoalz/curso_ebac_frontend**

#### 2. Vá para Configurações (Settings)
- Clique na aba **"Settings"** (Configurações) no topo do repositório
- Ela fica à direita, depois de "Insights"

#### 3. Role até "Danger Zone"
- No menu lateral esquerdo, você já está em "General"
- Role a página **até o final**
- Você verá uma seção vermelha chamada **"Danger Zone"**

#### 4. Change Repository Visibility
- Na "Danger Zone", procure por **"Change repository visibility"**
- Clique no botão **"Change visibility"**

#### 5. Selecione "Private"
- Uma janela popup vai aparecer
- Selecione a opção **"Make private"**
- Digite o nome do repositório para confirmar: **`apaschoalz/curso_ebac_frontend`**
- Clique em **"I understand, change repository visibility"**

#### 6. Confirme a Mudança
- Digite sua senha do GitHub se solicitado
- Pronto! ✅ Seu repositório agora é **privado**

---

## 🖼️ Visual Guide (O que você vai ver)

```
┌─────────────────────────────────────────────────────────┐
│ Settings                                                │
├─────────────────────────────────────────────────────────┤
│                                                         │
│ [Scroll down...]                                        │
│                                                         │
│ ╔═══════════════════════════════════════════════════╗ │
│ ║ ⚠️  Danger Zone                                    ║ │
│ ╠═══════════════════════════════════════════════════╣ │
│ ║                                                   ║ │
│ ║ Change repository visibility                      ║ │
│ ║ This repository is currently public.              ║ │
│ ║                                                   ║ │
│ ║ [Change visibility]  ← CLIQUE AQUI                ║ │
│ ║                                                   ║ │
│ ╚═══════════════════════════════════════════════════╝ │
└─────────────────────────────────────────────────────────┘
```

---

## 💻 Método 2: Via API do GitHub (Avançado)

Se você tem um **Personal Access Token** configurado:

### Usando cURL:

```bash
curl -X PATCH \
  -H "Accept: application/vnd.github+json" \
  -H "Authorization: Bearer SEU_TOKEN_AQUI" \
  -H "X-GitHub-Api-Version: 2022-11-28" \
  https://api.github.com/repos/apaschoalz/curso_ebac_frontend \
  -d '{"private":true}'
```

**Substitua `SEU_TOKEN_AQUI`** pelo seu token pessoal.

### Como criar um token:
1. GitHub → Settings (seu perfil, não do repo)
2. Developer settings
3. Personal access tokens → Tokens (classic)
4. Generate new token
5. Selecione scope: `repo` (full control)
6. Gere e copie o token

---

## ✅ Como Verificar se Está Privado

Depois de tornar privado, você verá:

### Na página do repositório:
- Um ícone de **cadeado 🔒** ao lado do nome
- Badge **"Private"** próximo ao nome do repositório

### Teste de privacidade:
1. Abra uma aba anônima/privada no navegador
2. Acesse: https://github.com/apaschoalz/curso_ebac_frontend
3. Você deve ver **"404 - Page not found"** ✅
4. Isso significa que está privado!

---

## 🔐 O Que Acontece Quando Você Torna Privado?

### ✅ Sim (funcionará):
- ✅ Você continua tendo acesso total
- ✅ Git push/pull continua funcionando normalmente
- ✅ Seus commits e histórico são preservados
- ✅ Branches existentes continuam funcionando
- ✅ Colaboradores que você adicionar terão acesso

### ❌ Não (será bloqueado):
- ❌ Pessoas sem permissão não podem ver o código
- ❌ Não aparece em pesquisas do Google
- ❌ Não aparece no seu perfil público
- ❌ Forks públicos são automaticamente deletados
- ❌ GitHub Pages para por padrão (mas pode reativar)

---

## 👥 Adicionar Colaboradores (Se Necessário)

Se você quiser dar acesso a alguém específico:

### Passo a Passo:
1. **Settings** → **Collaborators and teams** (menu lateral)
2. Clique em **"Add people"**
3. Digite o **username** ou **email** da pessoa
4. Escolha o nível de acesso:
   - **Read**: Apenas visualizar
   - **Write**: Pode fazer commits
   - **Admin**: Controle total
5. Clique em **"Add [username] to this repository"**
6. A pessoa receberá um convite por email

---

## 🆓 Limitações do Plano Gratuito

### GitHub Free (Conta Pessoal):
- ✅ **Repositórios privados ilimitados**
- ✅ Até **3 colaboradores** por repositório privado
- ✅ 2.000 minutos de GitHub Actions por mês
- ✅ 500 MB de GitHub Packages

### Se precisar de mais:
- **GitHub Pro**: $4/mês - colaboradores ilimitados
- **GitHub Team**: $4/usuário/mês - para organizações

---

## 🔄 Como Reverter (Tornar Público Novamente)

Se mudar de ideia:

1. Settings → Danger Zone
2. "Change repository visibility"
3. Selecione **"Make public"**
4. Digite o nome do repositório
5. Confirme

⚠️ **Cuidado**: Uma vez público, bots podem indexar seu código rapidamente!

---

## 🛡️ Melhores Práticas de Segurança

### ⚠️ ANTES de tornar privado, verifique se NÃO há:

- [ ] ❌ Senhas ou credenciais no código
- [ ] ❌ Chaves de API expostas
- [ ] ❌ Tokens de acesso
- [ ] ❌ Arquivos `.env` commitados
- [ ] ❌ Dados sensíveis de clientes

### Se encontrou algo sensível:

#### Opção 1: Remover do histórico (simples)
```bash
# Remove arquivo do histórico
git filter-branch --force --index-filter \
  "git rm --cached --ignore-unmatch arquivo_sensivel.txt" \
  --prune-empty --tag-name-filter cat -- --all

# Força push (CUIDADO!)
git push origin --force --all
```

#### Opção 2: Usar BFG Repo-Cleaner (recomendado)
```bash
# Instalar BFG
# https://rtyley.github.io/bfg-repo-cleaner/

# Remover arquivo
bfg --delete-files arquivo_sensivel.txt

# Limpar
git reflog expire --expire=now --all
git gc --prune=now --aggressive

# Push
git push origin --force --all
```

---

## 📞 Problemas Comuns

### "Não vejo a opção Change visibility"
**Solução**: Você precisa ser o **owner** do repositório. Se foi feito fork, você não pode mudar.

### "Diz que preciso fazer upgrade"
**Solução**: No plano Free, você pode ter repos privados, mas com limite de colaboradores. Remova colaboradores extras.

### "Meu git push parou de funcionar"
**Solução**:
```bash
# Re-autentique
git config --global credential.helper cache
git push  # Digite suas credenciais novamente
```

### "404 quando acesso o repo"
**Solução**: Você está deslogado! Faça login no GitHub primeiro.

---

## ✅ Checklist Final

Antes de tornar privado:

- [ ] ✅ Fiz backup do código localmente
- [ ] ✅ Verifiquei que não há dados sensíveis
- [ ] ✅ Sei quais colaboradores precisam de acesso
- [ ] ✅ Entendo que o repo sumirá das buscas
- [ ] ✅ Estou logado no GitHub como proprietário

Após tornar privado:

- [ ] ✅ Testei em aba anônima (deve dar 404)
- [ ] ✅ Vejo o cadeado 🔒 no repo
- [ ] ✅ Git push/pull ainda funciona
- [ ] ✅ Adicionei colaboradores necessários

---

## 🎯 Resumo Rápido

**Se você quer privacidade AGORA:**

1. Vá para: https://github.com/apaschoalz/curso_ebac_frontend/settings
2. Role até "Danger Zone"
3. "Change visibility" → "Make private"
4. Digite: `apaschoalz/curso_ebac_frontend`
5. Confirme
6. ✅ Pronto!

**Tempo estimado**: 30 segundos

---

## 🆘 Precisa de Ajuda?

- **Documentação oficial**: https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/managing-repository-settings/setting-repository-visibility
- **Suporte GitHub**: https://support.github.com/

---

**Status atual**: 🌍 Público
**Status desejado**: 🔒 Privado

**Vá fazer agora! Leva menos de 1 minuto!** 🚀
