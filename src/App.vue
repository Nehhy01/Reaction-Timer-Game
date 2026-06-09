<template>
  <h1>Nehhy Reaction Timer</h1>
  <button @click="handleBtnClick" class="play-btn" :class='{playing: isPlaying}'>Play</button>
  <div @click="handleBlockClick" class="game-area" v-show="showBlock">
    <Block/>
    </div>
    <div class="results-area" v-show="showResults">
      <Results :remark="remark" :reactionTime="reactionTime"/>
    </div>
</template>

<script>
import Block from './components/Block.vue';
import Results from './components/Results.vue';

export default {
  
  name: 'App',
  components: {
    Block, Results
  },
  data() {
    return {
      showBlock: false,
      showResults: false,
      remark: "Slow as a Pig",
      reactionTime: 0,
      isPlaying: false,
      startTime: null
    }    
  },

  methods: {
    handleBtnClick() {
      this.isPlaying = true;
      this.showResults = false;
      
      //block shows after 2 seconds 
      setTimeout(() => {
        this.showBlock = true;

        // start measuring time here
        this.startTime = Date.now()
      }, 2000);
    },

    handleBlockClick() {
      this.reactionTime = (Date.now() - this.startTime)
      this.remark = this.getRemark(this.reactionTime)
      
      // convert time to seconds then round it off to two places
      this.reactionTime /= 1000
      this.reactionTime = this.reactionTime.toFixed(2)
      this.showBlock = false;

      setTimeout(() => {
        this.isPlaying = false;
        this.showResults = true;
      }, 800)

    },

    getRemark(time) {
       if (time < 300) return "🚀 Incredible!";
      if (time < 400) return "⚡ Awesome!";
      if (time < 500) return "👍 Great!";
      if (time < 600) return "😊 Good!";
      if (time < 700) return "😐 Okay!";
      if (time < 800) return "🐌 Slow!";
      return "🐢 Very Slow!";
    }


  }


}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}

.play-btn {
  font-size: 1.2rem;
  padding: 10px 20px;
  background-color: #1ca467;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  transition: background-color 0.3s ease;
}
.play-btn:hover {
  background-color: #0cc267;
}

.play-btn.playing {
  cursor: not-allowed;
  background-color: #1ca46764;
}

.results-area {
  margin-top: 2rem;
}

</style>
