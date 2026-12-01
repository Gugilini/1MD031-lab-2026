<template>
 <header>
            <img src="/img/Spongebobbackground.png" alt="Header background">
            <h1>Welcome to The Krusty Krab</h1>
        </header>

        <main>
        <section id="burgers-section">
            <h2>Select burger</h2>
            <p>This is where you execute burger selection</p>

            <div class="wrapper">
              <Burger
                v-for="item in burgers"
                v-bind:burger="item" 
                v-bind:key="item.name"
                v-on:orderedBurger="addToOrder($event)"
              />
            </div>

            <div class="map-wrapper">
            <div id="map" v-on:click="setLocation">
                <div v-bind:style="{ left: location.x + 'px', top: location.y + 'px' }">
                    T
                </div>
            </div>
            </div>

        </section>
        
        <section id="order-section">
            <h3>Customer information</h3>
            <p>This is where you provide necessary information</p>
            <h4>Delivery information</h4>

            <p>
                <label for="fullname">Full name</label><br>
                <input type="text" id="fullname" v-model = "fullname" required="required" placeholder="Full name">
            </p>

            <p>
                <label for="email">E-mail</label><br>
                <input type="email" id="email" v-model ="email" required="required" placeholder="E-mail address">
            </p>

            <p>
                <label for="street">Street</label><br>
                <input type="text" id="street" v-model="street" placeholder="Street">
            </p>
                
            <p>
                <label for="House">House</label><br>
                <input type="number" id="House" v-model="house" placeholder="House">
            </p>

            <p>Payment options</p>
            
            <p>
                <select id="recipient" v-model="payment">
                    <option>Card</option>
                    <option>Cash</option>
                    <option>Check</option>
                </select>
            </p>

            <h3>Gender</h3>
            <p>
                <input type="radio" id="male" v-model="gender" value="male">
                <label for="male">Male</label><br>

                <input type="radio" id="female" v-model="gender" value="female">
                <label for="female">Female</label><br>

                <input type="radio" id="nonbinary" v-model="gender" value="non-binary">
                <label for="nonbinary">Non-binary</label><br>

                <input type="radio" id="undisclosed" v-model="gender" value="undisclosed">
                <label for="undisclosed">Undisclosed</label><br>
            </p>

            <p>
                <button type="button" v-on:click="submitOrder">
                    <img src="/img/PlaceMyOrder.png" alt="Burger Icon">
                </button>
            </p>
            
        </section>
        </main>

        <hr>
        <footer>
            End notes
        </footer>
</template>

<script>
import Burger from '../components/OneBurger.vue'
import io from 'socket.io-client'
import menu from '../assets/menu.json'

const socket = io("localhost:3000");

/*
MenuItem and BurgerArray are not used since we import the menu data from menu.json 
*/

function MenuItem(name, url, kCal, gluten, lactose, description) {
  this.name = name;
  this.url = url;
  this.kCal = kCal;
  this.gluten = gluten;
  this.lactose = lactose;
  this.description = description;
}

const BurgerArray = [
  new MenuItem("Krabby Patty", "/img/KrabbyPatty.png", 750, true, true, "The legendary treasure of the deep blue sea! Layered with melting cheese, crisp lettuce, and top-secret signature sauce."),
  new MenuItem("The Barnacle Burger", "/img/TheBarnacleBurger.png", 950, true, true, "Loaded for a high-tide appetite! This rugged masterpiece features a hearty beef patty topped with a mountain of golden, crispy deep-fried onion strings (the finest barnacles this side of the ocean), sharp melted cheddar, and a tangy kick of Trench Tartar sauce."),
  new MenuItem("The Salty Sailor Slider", "/img/TheSaltySailorSlider.png", 880, true, true, "Small in size, but mighty in flavor! A trio of savory sliders stacked high with melted Swiss cheese, smoky bacon, and a daring splash of zesty Abyss Aioli. Perfect for sailors who like a little danger with dinner.")
];


console.log(BurgerArray);


export default {
  name: 'HomeView',
  components: {
    Burger
  },
  data: function () {
    return {
      burgers: menu,
      fullname:"",
      email:"",
      street:"",
      house:"",
      payment:"Card",
      gender:"",
      orderedBurgers:{},
      location: { x: 0, y: 0}
    }

  },
  methods: {

    setLocation: function (event) {
    var offset = {
        x: event.currentTarget.getBoundingClientRect().left,
        y: event.currentTarget.getBoundingClientRect().top
    };
    this.location = {
        x: event.clientX - 10 - offset.x,
        y: event.clientY - 10 - offset.y
    };
    },

    submitOrder: function (){
        console.log({
            fullname: this.fullname,
            email: this.email,
            payment: this.payment,
            gender: this.gender,
            orderedBurgers: this.orderedBurgers
        });
        socket.emit("addOrder", {
        orderId: this.getOrderNumber(),
        details: this.location,
        orderItems: this.orderedBurgers,
        customerInfo: {
            fullname: this.fullname,
            email: this.email,
            gender: this.gender,
            payment: this.payment
        }
        });
    },

    addToOrder: function (event) {
        this.orderedBurgers[event.name] = event.amount;
    },

    getOrderNumber: function () {
      return Math.floor(Math.random()*100000);
    },
    addOrder: function (event) {
      var offset = {x: event.currentTarget.getBoundingClientRect().left,
                    y: event.currentTarget.getBoundingClientRect().top};
      socket.emit("addOrder", { orderId: this.getOrderNumber(),
                                details: { x: event.clientX - 10 - offset.x,
                                           y: event.clientY - 10 - offset.y },
                                orderItems: ["Beans", "Curry"]
                              }
                 );
    }
  }
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Luckiest Guy&family=Cormorant:wght@700&display=swap');

body {
    font-family: 'Luckiest Guy', cursive, sans-serif;
    font-size: 12pt;
    background-color:powderblue;
}
 
p {
    color: whitesmoke; 
    -webkit-text-stroke: 3px black;
    paint-order: stroke fill;
}

h1 {
    font-size: 52pt;
    color: firebrick;

    /*Make an outline for the header text*/
    -webkit-text-stroke: 5px maroon;
    paint-order: stroke fill;
    
}

main, header, footer, nav ul {
    max-width: 60rem;
    margin: 0 auto 0 auto;
}

main {
    background-color: peachpuff;
    border: solid maroon;
}

/* nav ul li {
    display: inline-block;
    background-color: grey;
    padding: 1em;
    margin: 1em;
} */

header {
    position: relative; 
    max-width: 75rem;
    height: 200px;
    margin: 20px auto; 
    overflow: hidden; 
    border: 10px double maroon;
}

header h1 {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    width: 100%;
    margin: 0;
    text-align: center;
    opacity: 1; /* Stays solid */
}


header img {
    display: block;
    width: 100%;
    height: 100%;
    object-fit: cover;
    opacity: 0.45; /* Only the image becomes semi-transparent */
}


nav ul {
    display: grid;
    grid-template-columns: repeat(auto-fill, 9.25em);
    gap: 1em;
    padding: 0;
}

nav li {
    display: block;
    background-color: grey;
    padding: 1em;
}

.Very-good {
    color: green;
}

.Master {
    color: green;
    font-weight: bold;
}

.ingredient{
    font-weight: bold;
}

#burgers-section{
    color: whitesmoke; 
    -webkit-text-stroke: 3px black;
    paint-order: stroke fill;
    text-align: center;

}

/* Resize the burger images so they fit inside the cards */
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

button:hover {
   background-color: lightskyblue;
   cursor: pointer;
}

section {
  margin: 20px;
  border-bottom: solid maroon;
  padding: 20px;
}

button {
  display: block;
  margin: 15px auto 0; 
}

button img {
  width: 200px;
  height: auto;
  display: block;
}

.wrapper {
    display: grid;
    grid-template-columns: repeat(3, 1fr); /* or e.g. 33.33% 33.33% 33.33% */
    gap: 15px; /* or grid-gap: 15px; */
}

 .box {
     background-color: papayawhip;
     border-radius: 5px;
     padding: 20px;
     font-size: 150%;
     border: 3px solid maroon;
 }

.map-wrapper {
  width: 100%;
  height: 450px;
  overflow: scroll;
  border: 3px solid maroon;
}

#map {
  width: 1920px;
  height: 1078px;
  background: url("/img/polacks.jpg");
  position: relative;
}

#map div {
  background: black;
  position:absolute;
  color: white;
  border-radius: 10px;
  width: 20px;
  height: 20px;
  text-align: center;
}
</style>