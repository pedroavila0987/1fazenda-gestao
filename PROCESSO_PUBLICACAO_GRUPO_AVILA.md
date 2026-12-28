# GRUPO AVILA RURAL — PACOTE DE ENTREGA

Este pacote reúne:
- Projeto web preparado para Vercel (Vite).
- Especificação principal `app.md`.
- Especificação complementar de categorias, catálogos e IA.
- Protótipos HTML anteriores, mantidos como referência.

## IMPORTANTE: o que esta entrega é — e o que ainda não é

O projeto web desta entrega é uma primeira versão funcional de interface, navegação, cadastros locais e lançamentos financeiros básicos. Os dados ficam no `localStorage` do navegador.

Ainda NÃO é um sistema de produção com dados compartilhados. Não inclui banco de dados remoto, login real, permissões, OCR/IA documental real, integração bancária, armazenamento seguro de documentos, sincronização entre dispositivos ou módulos operacionais completos. Não inserir documentos bancários/fiscais reais nesta versão.

Os arquivos de documentação descrevem o escopo maior pretendido; nem todas as funcionalidades descritas já estão implementadas no código.

## PARTE A — Publicar no GitHub

O projeto Vercel existente está conectado a um repositório GitHub. É necessário atualizar esse repositório com os arquivos desta pasta.

1. Baixe e extraia `grupo_avila_rural_entrega_completa.zip` no computador.
2. Abra o GitHub e entre no repositório que está conectado ao projeto Vercel `fazenda-gestao`.
3. Confira que está na branch de produção configurada no projeto. Nas capturas anteriores, a branch apareceu como `principal`; confirme isso em Vercel > Settings > Git se necessário.
4. Faça backup dos arquivos atuais do repositório antes de substituir qualquer coisa.
5. Envie para a RAIZ do repositório o conteúdo da pasta `grupo-avila-gestao-rural/`:
   - `index.html`
   - `package.json`
   - `vercel.json`
   - `.gitignore`
   - pasta `src/` com `main.js` e `style.css`
6. Não envie a pasta `documentacao/` para a raiz pública do site se não quiser expor os documentos de planejamento. Ela pode ficar no repositório ou ser guardada separadamente; para a implantação funcionar, só os arquivos listados no passo 5 são necessários.
7. Confirme o commit (mensagem sugerida: `Corrige estrutura Vite e configuração Vercel`).

## PARTE B — Conferir a Vercel

1. Abra o projeto `fazenda-gestao` na Vercel.
2. Entre em Settings > Build and Deployment (ou Build & Development Settings).
3. Configure:
   - Framework Preset: `Vite`
   - Install Command: `npm install`
   - Build Command: `npm run build`
   - Output Directory: `dist`
   - Root Directory: `./` (raiz do repositório), se o projeto estiver na raiz.
4. Salve as configurações, se tiver alterado.
5. Abra Deployments. O novo commit deve iniciar uma implantação automaticamente. Se não iniciar, use Redeploy na implantação mais recente depois de confirmar que o commit chegou ao GitHub.
6. Abra os Build Logs e confirme que o comando `npm run build` terminou sem erro.
7. Só depois clique em Visit e teste `https://fazenda-gestao-neon.vercel.app`.
8. Teste no computador e no celular: abrir a página, navegar, criar um lançamento de teste, criar uma categoria e exportar backup JSON.

## PARTE C — Domínio próprio

Só depois de o endereço `*.vercel.app` funcionar:
1. Em Vercel > Settings > Domains, mantenha `grupoavilarural.com.br` e `www.grupoavilarural.com.br`.
2. No registrador onde o domínio foi comprado, configure exatamente os registros DNS que a Vercel mostrar. Não copie valores de tutoriais antigos: use os valores atuais exibidos no painel.
3. Aguarde a validação DNS e o certificado HTTPS.
4. Defina qual endereço será o principal e redirecione o outro para ele, conforme a opção da Vercel.

## Se continuar aparecendo 404

- Verifique se `index.html` está na raiz do Root Directory configurado.
- Verifique se `package.json` também está nessa mesma raiz.
- Verifique se `src/main.js` e `src/style.css` existem.
- Confira Build Logs; um deployment marcado como Ready não garante que o conteúdo esperado foi publicado se a raiz estiver errada.
- Não altere DNS para corrigir erro 404 de aplicação: DNS e conteúdo publicado são problemas diferentes.

## Executar localmente (opcional)

Requer Node.js instalado:
```bash
npm install
npm run dev
```
Para validar o build:
```bash
npm run build
npm run preview
```

## Arquivos que a Vercel precisa na raiz

```text
index.html
package.json
vercel.json
src/
  main.js
  style.css
```
