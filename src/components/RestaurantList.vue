<template>
  <div>
    <h1>{{ msg }}</h1>
    <h2>{{ title }}</h2>
    <ul>
      <li v-for="restaurant in restaurants" 
      :key="restaurant.id"
      @click="selectRestaurant(restaurant)">
        {{ restaurant.name }}
        <div v-if="selectedRestaurant != null">
        <p>상세보기</p>
        {{ restaurant.name }}/ {{ restaurant.category }} / 평점: {{ restaurant.rating }}
      </div>
      </li>
    </ul>
  </div>
</template>

<script>
export default {
  name: 'HelloWorld',
  data(){
    return{
      title:'오늘 뭐 먹지? - 주변 식당 추천', // 여기에 새로운 데이터 생성
      restaurants: [
        {id: 1, name: '궁동 국밥', category: '한식', rating: 4.5},
        {id: 2, name: '어은동 파스타', category: '양식', rating: 4.0},
        {id: 3, name: '봉명동 라멘', category: '일식', rating: 4.3},
      ],
      selectedRestaurant: null,
    }
  },
  methods:{
    selectRestaurant(restaurant){
      // restaurant는 사용자가 클릭한 식당의 정보
      alert(restaurant.name + '을(를) 선택하셨습니다!');
      console.log(restaurant.name)
      this.selectedRestaurant=restaurant.name,
      console.log('selectedRestaurant: ' + this.selectedRestaurant)
    }
  },
}
</script>

<style>

</style>
