<template>
    <button @click="changelanguage()">Change language</button>
    <Calendar locale= "en" :masks="{ weekdays: 'WWW' }" :attributes='attrs' @dayclick = "DayClick"/>
</template>

<script setup>
import { Calendar } from 'v-calendar';
import 'v-calendar/style.css';
import { computed } from 'vue';

const attrs = computed(() =>[
    {
        key: 'today',
        highlight: {
            color: 'blue',
            fillMode: 'outline',
        },
        dates: new Date(),
    }
    
]); 



const changelanguage = () => {
    Calendar, {
        locale: "ru"
    }
        console.log("q");

}

const DayClick = (date) => {
    alert(date.date);
}

</script>