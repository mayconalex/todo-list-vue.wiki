### 1. Vue.js

*   **Possui Versionamento Semântico? R.: Sim.**
    *   Vue.js adota o Versionamento Semântico para todas as suas bibliotecas e pacotes. As mudanças são comunicadas através do versionamento, permitindo que os desenvolvedores gerenciem atualizações com segurança.
    *   **Evidência:** [Releases · vuejs/core](https://github.com/vuejs/core/releases)

*   **Possui Long-term Support (LTS)? R.: Sim.**
    *   Quando uma nova versão principal é lançada (como o Vue 3), a versão principal anterior (Vue 2) entra em modo LTS. Durante esse período, ela continua a receber correções de segurança críticas e de bugs por um tempo determinado, mas não recebe novas funcionalidades. O Vue 2 foi a primeira versão a passar por este ciclo.
    *   **Evidência:** [Vue.js](https://v2.vuejs.org/lts/)

---

### 2. Vite.js

*   **Possui Versionamento Semântico? R.: Sim.**
    *   Vite segue estritamente o formato `MAJOR.MINOR.PATCH` para suas versões. Isso é evidente em sua página de lançamentos, onde cada nova funcionalidade, correção ou mudança disruptiva é versionada de acordo com as regras do SemVer.
    *   **Evidência:** [Releases · vitejs/vite](https://github.com/vitejs/vite/releases)

*   **Possui Long-term Support (LTS)? R.: Indiretamente.**
    *   O Vite não possui sua própria política de LTS. Em vez disso, a política de suporte do Vite está atrelada ao ciclo de vida das versões LTS do Node.js. O Vite garante compatibilidade com as versões LTS ativas do Node.js e encerra o suporte para versões do Node que atingem o fim de seu ciclo de vida (EOL).
    *   **Evidência:** [Migration from v6 | Vite](https://vitejs.dev/guide/migration.html)