# Meus Links - Encurtador de URLs com Banco de Dados

Um encurtador de URLs com Node.js + Express + SQLite. Perfeito para deploy na Vercel!

## ✨ Funcionalidades

- ✅ Criar links encurtados com nomes personalizados
- ✅ Editar nome e URL de links existentes
- ✅ Deletar links
- ✅ Copiar URL encurtada para clipboard
- ✅ Contador de cliques automático
- ✅ Redirecionamento instantâneo
- ✅ Banco de dados SQLite
- ✅ Design responsivo e elegante
- ✅ API REST completa

## 🚀 Deploy na Vercel

### 1. Preparar no GitHub

```bash
# Inicializar git
git init

# Adicionar todos os arquivos
git add .

# Fazer commit
git commit -m "Initial commit"

# Adicionar remote (substitua USER/REPO)
git remote add origin https://github.com/USER/meuslinks.git

# Push
git branch -M main
git push -u origin main
```

### 2. Deploy na Vercel

1. Acesse https://vercel.com/new
2. Clique em "Import Git Repository"
3. Selecione seu repositório `meuslinks`
4. Clique em "Deploy"

Pronto! Seu encurtador estará online em minutos.

## 💻 Desenvolvimento Local

### Instalação

```bash
npm install
```

### Rodar localmente

```bash
npm run dev
```

Acesse `http://localhost:3000`

## 📁 Estrutura

```
meuslinks/
├── server.js           # Servidor Express
├── package.json        # Dependências
├── vercel.json         # Configuração Vercel
├── public/
│   └── index.html      # Interface
└── links.db            # Banco de dados SQLite
```

## 🔌 API Endpoints

- `POST /api/links` - Criar novo link
- `GET /api/links` - Listar todos os links
- `GET /api/links/:shortCode` - Obter link (incrementa cliques)
- `PUT /api/links/:id` - Editar link
- `DELETE /api/links/:id` - Deletar link
- `GET /:shortCode` - Redirecionar para URL original

## 📝 Exemplo de Uso

### Criar link
```bash
curl -X POST http://localhost:3000/api/links \
  -H "Content-Type: application/json" \
  -d '{
    "originalUrl": "https://exemplo.com/pagina-muito-longa",
    "customName": "Meu Link"
  }'
```

### Listar links
```bash
curl http://localhost:3000/api/links
```

### Deletar link
```bash
curl -X DELETE http://localhost:3000/api/links/1
```

## 🎨 Design

- Interface moderna e intuitiva
- Totalmente responsivo
- Gradiente roxo elegante
- Animações suaves

## 📦 Dependências

- **express** - Framework web
- **sqlite3** - Banco de dados
- **body-parser** - Parser de JSON
- **cors** - CORS middleware

## 🔒 Segurança

- Validação de entrada
- Proteção contra SQL injection
- Códigos únicos para cada link

## 📄 Licença

MIT
