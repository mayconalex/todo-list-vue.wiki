---

### 1. A01:2021 - Broken Access Control

Se manifesta pela ausência de um mecanismo de autorização. A aplicação não tem o conceito de "usuários" ou "propriedade de dados". Qualquer pessoa que acesse a página pode ver, adicionar e remover todas as tarefas, pois não há verificação para garantir que um usuário só possa manipular seus próprios dados. Em um cenário real, isso permitiria que um usuário visualizasse e apagasse as tarefas de outro.

**Evidências:**

Arquivo: [`App.vue:14:24:39`](https://github.com/mayconalex/todo-list-vue/blob/33bdb6703c5edbf5186594c0534d9fe530c0cf21/src/App.vue)

* A lista de tarefas é gerenciada por uma única variável reativa que não está associada a nenhum usuário específico.
    ```typescript
    const todos = ref<Todo[]>([
      { id: id++, text: 'Aprender Vue.js', completed: false },
      { id: id++, text: 'Criar um projeto incrível', completed: false }
    ])
    ```
* As funções `addTodo` e `removeTodo` manipulam diretamente este estado global sem qualquer verificação de permissão.
    ```typescript
    function removeTodo(todo: Todo) {
      todos.value = todos.value.filter((t) => t.id !== todo.id)
    }
    ```

**Como Resolver:** As tarefas não deveriam ser armazenadas no frontend. Elas deveriam ser salvas em um banco de dados e associadas a um ID de usuário.

---

### 2. A03:2021 - Injection

O risco ocorre quando a aplicação incorpora dados não confiáveis em sua saída sem a devida sanitização. No caso da To-Do List, um usuário mal-intencionado poderia tentar inserir um script malicioso como texto de uma tarefa. Se a aplicação renderizar esse texto como HTML, o script será executado no navegador de outros usuários, podendo roubar informações ou executar ações indesejadas.

**Evidências:**

Arquivo: [`App.vue:56`](https://github.com/mayconalex/todo-list-vue/blob/33bdb6703c5edbf5186594c0534d9fe530c0cf21/src/App.vue)

* O texto da tarefa (`todo.text`) é exibido usando a sintaxe de interpolação do Vue (`{{ }}`).
    ```html
    <ul>
      <li v-for="todo in todos" :key="todo.id">
        ...
        <span>{{ todo.text }}</span>
        ...
      </li>
    </ul>
    ```

**Como Resolver:** o Vue.js mitiga automaticamente este risco específico ao renderizar texto com `{{ }}`. Ele sanitiza o conteúdo, convertendo caracteres HTML (como `<` e `>`) em entidades (`&lt;` e `&gt;`), o que impede o navegador de executar scripts. No entanto, o risco conceitual de injeção existe no design. Portanto, a principal medida é nunca desativar os mecanismos de segurança do framework. Continuar usando `{{ }}` para renderizar dados de texto e evitar o uso de `v-html` com conteúdo vindo do usuário.

---

### 3. A09:2021 - Security Logging and Monitoring Failures

A aplicação não possui nenhum tipo de registro (log) ou monitoramento de eventos de segurança. Se um ataque ocorrer (por exemplo, um bot tentando adicionar milhares de tarefas para causar DDoS, ou um invasor tentando explorar uma falha de injeção), não haveria nenhum registro para detectar, alertar ou investigar o incidente.

**Evidências:**

Arquivo: [`App.vue:24:39`](https://github.com/mayconalex/todo-list-vue/blob/33bdb6703c5edbf5186594c0534d9fe530c0cf21/src/App.vue)

* As funções `addTodo` e `removeTodo` executam ações de escrita e exclusão, que são eventos de segurança relevantes, mas não há nenhuma chamada para um serviço de log.
    ```typescript
    function addTodo() {
      if (newTodo.value.trim() !== '') {
        todos.value.push({ ... });
        newTodo.value = '';
        // Nenhum log é gerado aqui.
      }
    }
    ```

**Como Resolver:**
O backend deve ser responsável por registrar:
* Toda tentativa de login (bem-sucedida ou falha);
* Criação, modificação ou exclusão de qualquer tarefa (registrando qual usuário realizou a ação e de qual endereço IP);
* Erros de validação ou tentativas de acesso negado.