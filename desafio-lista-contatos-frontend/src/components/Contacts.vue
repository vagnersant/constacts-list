<script>
import { ref } from 'vue'
import Contact from '@/components/Contact.vue'
import axios from 'axios'
export default {
  name: 'App',
  data() {
    return {
      // List de contatos serão obtidos à partir de uma API
      contacts: ref([]),

      contact: {
        name: '',
        email: '',
        photo: ''
      },

      contactOld: {
        name: '',
        email: '',
        photo: ''
      },

      addContact: false,
      contactList: false
    }
  },
  components: {
    Contact
  },
  methods: {

    // Método para adicionar um contato a uma API
    async createContact() {
      try {
        const response = await axios.post('http://127.0.0.1:5000/contacts', this.contact);
        console.log(`Contact ${response.data.contact.name}: ` , response.data.message);
        this.contacts.push(response.data.contact);
        this.contact = { name: '', email: '', photo: '' }; // Clear the form
      } catch (error) {
      // Se o contato já existir, perguntar se deseja atualizar os dados.
        if (confirm (`Deseja atualizar os dados de ${this.contactOld.name}?`)) {
          // Atualiza os dados de contato por meio do PUT ou PATCH
          const response = await axios.put(`http://127.0.0.1:5000/contacts/${this.contactOld.email}`, this.contact);
          if (response.status === 200) {
            console.log(`Contato ${this.contact.name} atualizado com sucesso.`);
            this.contacts.push(response.data.contact); // Adiciona o contato atualizado à lista
          } else {
            console.error('Erro ao atualizar contato:', response.statusText);
            alert('Erro ao atualizar contato. Tente novamente.');
          }
        }
      } finally {
        await this.clearForm();
      }
    },

    async clearForm() {
      this.contact = { name: '', email: '', photo: '' }; // Clear the form
      await this.getContacts();
    },

    // Método para obter uma lista de contatos de uma API

    /* Declara o método getContacts como assíncrono, permitindo o uso de await para lidar com operações assíncronas, como requisições HTTP. */
    async getContacts() {

      /* Inicia um bloco try para capturar possíveis erros durante a execução do código dentro dele. */
      try {

        /* Faz uma requisição HTTP GET para o endpoint http://127.0.0.1:5000/contacts usando o axios. 
        A resposta da API é armazenada na variável response. */
        const response = await axios.get('http://127.0.0.1:5000/contacts')
        
        /* Atualiza a propriedade reativa contacts com os dados retornados pela API, que estão na propriedade data.contacts da resposta. */
        this.contacts = response.data.contacts

        /* Exibe no console os contatos obtidos da API, útil para depuração. */
        console.log('Fetched contacts:', this.contacts)

      /* Inicia um bloco catch para capturar e tratar erros que possam ocorrer durante a execução do bloco try. */
      } catch (error) {

        /* Exibe no console uma mensagem de erro e os detalhes do erro capturado, útil para identificar problemas na requisição. */
        console.error('Failed to fetch contacts:', error)
      }
    },

    // Método para remover um contato de uma API
    removeContact(contact) {
      if (confirm(`Apagar o contato: ${contact.email}?`)) {
        try {
          const response = axios.delete(`http://127.0.0.1:5000/contacts/${contact.email}`);
          this.contacts.splice(this.contacts.indexOf(contact), 0)
        } catch (error) {
          console.error(`Erro ao remover o contato: ${response}.`, error)
        }
      };
      this.clearForm();
    },

    /* 
    Método para preparar os dados para edição de um contato
    Coloca os dados do contato no formulário e remove o contato da lista
    O contato é removido da lista para evitar duplicação de contatos
    */
    async editContact(contact) {
        // Colocar os dados do contato no formulário
        this.contact = contact
        
        // Copiar os dados do contato para o contato antigo
        this.contactOld = { ...contact }

        // Remover o contato da lista
        this.contacts.splice(this.contacts.indexOf(contact), 1)
    },

    // Método para exibir a lista de contatos
    showContactList() {
      this.contactList = !this.contactList
    },

    // Método para exibir o formulário de adição de contato
    showAddContact() {
      this.addContact = !this.addContact
    }

  },

  mounted() {
    this.getContacts()
  }
}
</script>

<template>
  <!-- Este app insere um contato na lista de contatos lidos de uma matriz obtida pelo acesso a uma API. -->
  <div>
    <h1 v-on:click="showAddContact">Add contact</h1>
    <form @submit.prevent="createContact" v-if="addContact">
      <input type="text" v-model="contact.name" placeholder="Name" required>
      <input type="email" v-model="contact.email" placeholder="Email" required>
      <input type="url" v-model="contact.photo" placeholder="Photo URL" required>
      <button type="submit">Add</button>
    </form>
  </div>

  <!-- Este app exibe uma lista de contatos lidos de uma matriz. -->
  <div>
    <h1 v-on:click="showContactList">Contacts list</h1>
    <ul v-if="contactList">
      <li v-for="contact in contacts" :key="contact.email" v-on:click="editContact(contact)">
        <Contact :contact="contact"/>
        <button v-on:click="removeContact(contact)">Remove</button>
      </li>
    </ul>
  </div>

</template>

<style scoped>
h1 {
  font-size: 1.5em;
  color:#ffffff;
  background-color: #797979;
  padding: 10px;
  margin: 10px;
  border-radius: 10px;
  transition: all 0.3s ease;
}

h1:hover {
  background-color: #292929;
  color: #d6d6d6;
  font-size: 1.6em;
  cursor: pointer;
}

ul {
  list-style-type: none;
  padding: 0;
}

li {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 10px;
  margin: 10px;
  border: 1px solid #ffffff; /* Adiciona uma borda cinza */
  border-radius: 5px; /* Adiciona cantos arredondados */
  transition: all 0.3s ease; /* Adiciona uma transição suave */
}

li:hover {
  background-color: #ffffe1; /* Altere a cor de fundo ao passar o mouse */
  transform: scale(1.02); /* Aumenta ligeiramente o tamanho */
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);   /* Adiciona uma sombra suave */
  cursor: pointer;/* Altera o cursor para uma mão ao passar o mouse */
}

button {
  background-color: #f44336;
  color: white;
  border: none;
  padding: 5px 10px;
  border-radius: 5px;
  cursor: pointer;
}

button:hover {
  background-color: #d32f2f;
}

button:active {
  background-color: #f44336;
}

button:focus {
  outline: none;
}

input {
  padding: 5px;
  margin: 5px;
  border-radius: 5px;
  border: 1px solid #ccc;
}

input:focus {
  outline: none;
}

form {
  display: flex;
  flex-direction: column;
  margin: 10px;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 5px;
}

</style>