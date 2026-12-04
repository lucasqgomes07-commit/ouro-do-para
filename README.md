# 🫐 Ouro do Pará

> *O açaí é o ouro do Pará.*

Aplicação de página única (SPA) em **React** sobre o açaí de Belém: os tipos que a gente encontra nas batedeiras e o lugar que ele ocupa na mesa do paraense.

Projeto da disciplina **Laboratório de Desenvolvimento Web** (CESUPA, Ciência da Computação, Profa. Suzana Sousa).

### 🌐 [Ver o site no ar](https://lucasqgomes07-commit.github.io/ouro-do-para/)

<p>
  <img src="https://img.shields.io/badge/React-19-0A0A0A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React 19" />
  <img src="https://img.shields.io/badge/React_Router-7-0A0A0A?style=for-the-badge&logo=reactrouter&logoColor=F44250" alt="React Router 7" />
  <img src="https://img.shields.io/badge/CSS_Modules-0A0A0A?style=for-the-badge&logo=cssmodules&logoColor=white" alt="CSS Modules" />
</p>

## 📄 Páginas

| Rota | Página | Conteúdo |
|---|---|---|
| `/` | **Home** | Chamada principal, foto da colheita e botão para ver os tipos de açaí |
| `/tipos` | **Tipos** | Os três tipos de açaí em cards: **grosso** (especial), **médio** e **fino** (popular). O que muda entre eles é a quantidade de água na hora de bater |
| `/por-que-acai` | **Sobre** | Por que escolhi o tema e como o açaí é consumido em Belém: com farinha d'água, tapioca, peixe frito ou charque |

## ⚛️ Conceitos de React usados

- **Rotas com React Router:** `BrowserRouter`, `Routes` e `Route`, com uma rota-pai que aplica o mesmo layout a todas as páginas
- **Layout compartilhado com `<Outlet />`:** a barra de navegação e o rodapé aparecem em todas as páginas sem repetir código
- **`NavLink` com estado ativo:** o link da página atual fica destacado no menu
- **Componentes reutilizáveis com props:** o `CardAcai` recebe `nome`, `foto`, `texto` e `dica` (opcional, com renderização condicional)
- **CSS Modules:** cada componente tem seu próprio `.module.css`, sem conflito de nomes de classe

## 🗂️ Estrutura

```
src/
├── App.js                  # Rotas
├── index.js
├── index.css               # Estilos globais
├── assets/                 # Fotos do açaí e da colheita
├── components/
│   ├── Layout/             # Navbar + <Outlet /> + Rodapé
│   ├── Navbar/             # Menu com NavLink
│   ├── CardAcai/           # Card de cada tipo de açaí
│   └── Rodape/             # Rodapé com o autor
└── pages/
    ├── Home/
    ├── Catalogo/           # Página "Tipos"
    └── Sobre/              # Página "Por que açaí?"
```

## ▶️ Como rodar

Precisa ter o [Node.js](https://nodejs.org/) instalado.

```bash
git clone https://github.com/lucasqgomes07-commit/ouro-do-para.git
cd ouro-do-para
npm install
npm start
```

O site abre em `http://localhost:3000`. Para gerar a versão de produção, use `npm run build`.

## 🚀 Publicação

O site está publicado no **GitHub Pages** a partir da pasta `docs/`. Para atualizar, rode `npm run build`, copie o conteúdo de `build/` para `docs/` (incluindo uma cópia do `index.html` como `404.html`, para que as rotas funcionem ao abrir um link direto) e envie as mudanças.

## 👤 Autor

**Lucas Quadros Gomes**, estudante de Ciência da Computação no CESUPA, em Belém (PA).

[GitHub](https://github.com/lucasqgomes07-commit) · [LinkedIn](https://www.linkedin.com/in/lucas-gomes-9aa469446)

*Açaí bom é açaí raiz!!!* 🌿
