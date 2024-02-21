<template>
  <NavBar />
  <router-view/>
</template>

<script>
import NavBar from "./components/NavBar.vue"
import "bootstrap/dist/css/bootstrap.min.css"
import "bootstrap/dist/js/bootstrap"
// import $ from "jquery"

export default {
  components:{
    NavBar
  },
  // setup() {

  //   $.ajax({
  //     url: "http://localhost:4000/api/user/account/register/",
  //     type: "post",
  //     data: {
  //       username: "jzk2",
  //       password: "jzk2",
  //       confirmedPassword:"jzk2",
  //     },
  //     success(resp) {
  //       console.log("success");
  //       console.log(resp);
  //     },
  //     error(resp) {
  //       console.log("error");
  //       console.log(resp);
  //     }
  //   })
  // }
}
</script>


<style>
body {
  background-image: url("@/assets/images/background.png");
  background-size: cover;
}
</style>
