<template>

  <div id="slider">
    <figure>
      <img src="../assets/Chapchae.jpg">
      <img src="../assets/Tteokbokki.jpg">
      <img src="../assets/MusselSoup.jpg">    
      <img src="../assets/Chapchae.jpg">
    </figure>
  </div>
 

  <router-view/>
  
</template>
  
<script>

  export default {
    name: 'HomeBody'
  }

</script>
  
<style scoped>


  #slider {
    overflow: hidden;
    margin-top: -5vh; /*to hide router on top */
  }

  #slider figure {
    position: relative;
    width: 400%;
    height: 100%;
    margin: 0;
    left: 0;
    object-fit: cover;
    animation: 33s slider infinite; 
  } 

  #slider figure img {
    float: left;
    width: 25%;  /* 100 / 4 including last image (dup of image1) */ 
    transform: translate3d(0, 0, 0); /* prevents potential flickering on some browsers */
    backface-visibility: hidden;
  }

 @keyframes slider {

    /* Image 1 */
    0% {transform: translateX(0);}
    30.3% {transform: translateX(0);}
    33.3% {transform: translateX(-25%);} /* move to image 2 */

    /* Image 2 */
    60.6% {transform: translateX(-25%);}
    63.6% {transform: translateX(-50%);} /* move to image 3 */
    
    /* Image 3 */
    90.9% {transform: translateX(-50%);}
    93.9% {transform: translateX(-75%);} /* move to image 1 (duplicate) */

    /* Image 4 (duplicate of image 1) (90% to 100% stay) */
    /* It stays here until 100% where it instantly jumps back to 0% to loop */
    100%{transform: translateX(-75%);}

 }

</style>