# Como publicar alterações no GitHub

## Repositório atual
- **Remote:** `origin` → https://github.com/odisseumilionario-sketch/SUAVEZ

## Passos (na pasta do projeto)

1. **Salvar todos os arquivos** no editor.

2. **Ver o que mudou:**
   ```bash
   git status
   ```

3. **Incluir as alterações e fazer commit:**
   ```bash
   git add .
   git commit -m "Descrição das suas alterações"
   ```

4. **Enviar para o GitHub:**
   ```bash
   git push origin main
   ```

O Git pode pedir usuário e senha. Use seu **usuário do GitHub** e um **Personal Access Token** (não use a senha da conta). Crie um token em: https://github.com/settings/tokens (e nunca compartilhe o token).

## Se quiser voltar ao repositório SUAVEZ-main

```bash
git remote set-url origin https://github.com/odisseumilionario-sketch/SUAVEZ-main.git
```
