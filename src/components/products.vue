<template>

  <ul>

    <li v-for="phone in phones ":key="phone.name">
      {{phone.name}} -Price - {{phone.price}} -Stock:{{phone.amount}}
    </li>

  </ul>

</template>

<script>
  export  default {
    name:'Products',

    data() {
      return {
        phones: [
          {
            name: 'iPhone 15',
            price: 899,
            amount: 32
          },
          {
            name: 'Samsung Galaxy S24',
            price: 849,
            amount: 18
          },
          {
            name: 'Google Pixel 9',
            price: 799,
            amount: 0
          },
          {
            name: 'OnePlus 12',
            price: 699,
            amount: 14
          },
          {
            name: 'Xiaomi 14',
            price: 749,
            amount: 9
          },
          {
            name: 'Nothing Phone (2)',
            price: 599,
            amount: 0
          },
          {
            name: 'Motorola Edge 50 Pro',
            price: 649,
            amount: 21
          },
          {
            name: 'Sony Xperia 1 VI',
            price: 1299,
            amount: 5
          },
          {
            name: 'Samsung Galaxy A55',
            price: 449,
            amount: 0
          },
          {
            name: 'iPhone 16 Pro',
            price: 1099,
            amount: 12
          }
        ]
      }
    },

    beforeCreate() {
      console.log("before create")
    },

    created () {
      console.log("created")
    },

    beforeMount() {
      console.log("beforeMount")
    }


  }
</script>