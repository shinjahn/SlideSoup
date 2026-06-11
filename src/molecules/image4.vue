<template>

  <div id="slider">
    <figure>
      <img src="../assets/Chapchae.jpg">
      <img src="../assets/Tteokbokki.jpg">
      <img src="../assets/MusselSoup.jpg"> 
      <img src="../assets/DumplingSoup.jpg">   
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
    width: 500%;
    height: 100%;
    margin: 0;
    left: 0;
    object-fit: cover;
    animation: 55s slider infinite; 
  } 

  #slider figure img {
    float: left;
    width: 20%;  /* 100 / 5 including last image (dup of image1) */ 
    transform: translate3d(0, 0, 0); /* prevents potential flickering on some browsers */
    backface-visibility: hidden;
  }


@keyframes slider {

    /* Calculation: Each image is displayed for 10s (static) and move in 1s (transition)
       Total steps are 7 (including the duplicate), but we have 6 transitions
       Each image's stop point percentage is (index * 11s / 55s * 100%)
       Move point is (index * 11s - 1s / 55s * 100%)
    */

    /* image 1: End hold at 10s */
    0% {transform: translateX(0);}
    18.18% {transform: translateX(0);} /* 10s/55s*100, stay at 0% */
    20% {transform: translateX(-20%);} /* 11s/55s*100, move to image 2 */


    /* Image 2: End hold at 21s, move to image 3 at 22s */
    38.18% {transform: translateX(-20%);} /* 21s/55s*100 */
    40% {transform: translateX(-40%);} /* 22s/55s*100 */


    /* Image 3: End hold at 32s, move to image 4 at 33s */
    58.18% {transform: translateX(-40%);} /* 32s/55s*100 */
    60% {transform: translateX(-60%);} /* 33s/55s*100 */

    /* Image 4: End hold at 43s, move to image 5 at 44s */
    78.18% {transform: translateX(-60%);} /* 43s/55s*100 */
    80% {transform: translateX(-80%);} /* 44s/55s*100 */  

    /* Image 5 (duplicate of Image 1): End hold at 54s, Infinite reset at 55s */
    98.18% {transform: translateX(-80%);} /* 54s/55s*100 */   

    100% {transform: translateX(-80%);}  /* 55s/55s*100 */

 }

</style>