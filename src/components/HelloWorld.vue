<template>
  <div class="hello">
    <em style="font-size: 200px;">{{ humor }}</em>
    <p style="font-size: 80px;background: orchid;">下面请看我的self-introduction</p>
    <hr/>
    <img src="../assets/2.png" alt="帅气逼人" width="500px" >
    <hr color="blue" width="50px"/>


    <b style="font-size: 140px;">我的名字是：<br/>罗郑亦!!!<br></b>
    <a href="/3.png" style="font-size: 50px;">点击可看照片</a>
    <hr color="blue" width="50px"/>

    <b style="font-size: 140px;">下面是一段<del>废话</del>的自我陈述。</b>
    <p style="font-size: 100px;">  我来自软院，喜欢计算机方面的各种知识，同样喜欢迎接各种挑战，开学的这段时间内，在面前题的帮助下，开始不断地搜各种教程、狂补各方面的知识，不断练习，终于从纯小白变成了稍稍入一点门的新人（）。我很享受在这个过程中不断发现问题与解决问题，并希望能够加入先锋网络中心这个集体中，不断挑战自己，提升能力。</p>

    <hr color="yellow" size="30px"/>
    <b style="font-size: 140px;">下面是一段有关个人特长与兴趣爱好的内容，如果面试时间不够长，可以不看orz。</b>
    <p style="font-size: 80px;">本人爱好画画</p>
    <a href="/4.png" style="font-size: 50px;">请看1</a>
    <a href="/5.png" style="font-size: 50px;">请看2</a>
    <div>{{ yiyeye }}</div>
    <div v-html="yiyeye"></div>
   
  </div>
</template>

<script>

export default {
  name: 'HelloWorld',
 
  data(){
    return{
      humor:"美丽的学姐、帅气的学长：",
      yiyeye:"<a href='https://www.neupioneer.team/mengxin/2025/network/net/'>yiye</a>"
    }
  }
}
</script>

