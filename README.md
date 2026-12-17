# MORRO DO CHAPADÃO — Portal pronto para configurar

A senha administrativa já está configurada no arquivo `.env`:
- O painel ADM pede somente a senha.
- Senha definida: `manotudo244`.
- Não existe campo de e-mail.

## Para executar
1. Instale Node.js 20 ou superior.
2. Abra um terminal nesta pasta.
3. Execute `npm install`.
4. Execute `npm start`.
5. Abra `http://localhost:3000`.

Na hospedagem, envie a pasta completa, incluindo o arquivo `.env`, e use o comando de inicialização `npm start`. A hospedagem precisa aceitar Node.js e manter o banco SQLite.

## Conteúdo
- `index.html`, `style.css`, `script.js`: interface do site.
- `server.js`: backend e autenticação administrativa.
- `.env`: senha administrativa e segredo de sessão, usados somente pelo servidor.
- `members-seed.json`: membros com ID identificados nas capturas.
- `assets/`: imagens e quadro de hierarquia.
- `package.json`: dependências e comando de inicialização.

## Importante
O site não está publicado na internet por este arquivo ZIP. Ele está pronto com a senha configurada, mas ainda precisa ser executado em uma hospedagem Node.js. Não publique o arquivo `.env` em repositórios públicos. Use HTTPS e mantenha cópias de segurança do banco `chapadao.db`.
