# Briefing de criação de site

Arquivos
- index.html            formulário
- scss/                 estilos-fonte (main.scss + _tokens.scss)
- css/main.css          CSS compilado (já incluído)
- js/main.js            tema, validação, envio por e-mail e PDF
- js/config.js          chave do Web3Forms e nome da marca
- js/vendor/            biblioteca jsPDF (local, sem CDN)

Compilar o SCSS (só se você editar scss/)
    npm install -g sass
    sass --watch scss/main.scss css/main.css

Colocar para funcionar
1. web3forms.com > "Create your Access Key" > informe o e-mail que vai receber os briefings.
2. Cole a chave em js/config.js (WEB3FORMS_KEY).
3. Teste local: abra a pasta no VS Code com a extensão Live Server (ou rode `npx serve`).
4. Publique no Vercel (GitHub > Vercel > Add New Project > Framework "Other", sem build).
