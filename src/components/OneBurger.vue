<template>
  <div class ="box">
      <h3>{{ burger.name }}</h3>
      <img :src="burger.url" :alt="burger.name">

      <dl>
          <dd>{{ burger.description }}</dd>
      </dl>

      <ul>
          <li>{{ burger.kCal }} kCal</li>
          <li v-if="burger.lactose">Contains <span class="ingredient">lactose</span></li>
          <li v-if="burger.gluten">Contains <span class="ingredient">gluten</span></li>
      </ul>

      <p> 
        Amount: {{ amountOrdered }}

        <button  type="button" v-on:click="addBurger">
            Add +
        </button>

        <button type="button" v-on:click="removeBurger">
            Decrease -
        </button>

      </p>


  </div>
</template>

<script>
export default {
  name: 'OneBurger',
  props: {
    burger: Object
  },

data: function () {
    return {
    amountOrdered: 0,
    }
},

methods: {
    addBurger: function () {
      this.amountOrdered += 1;
      this.$emit('orderedBurger', { 
        name:   this.burger.name,                   
        amount: this.amountOrdered          
      });
      },

      removeBurger: function () {
        if (this.amountOrdered > 0) {
          this.amountOrdered -= 1;
          this.$emit('orderedBurger', { 
          name:   this.burger.name,                   
          amount: this.amountOrdered          
        });
        }
      }
}
}

</script>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped>

#burgers-section{
    color: whitesmoke; 
    -webkit-text-stroke: 3px black;
    paint-order: stroke fill;
    text-align: center;

}

#burgers-section img {
    width: 100%;
    height: auto;
    display: block;
    border: solid maroon;
}

#burgers-section h2 {
    font-size: 4rem; 
    margin: 16px 0 8px;
}
</style>

