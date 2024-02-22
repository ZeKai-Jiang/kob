<template>
    <ContentField>我的Bot</ContentField>
</template>

<script>
import ContentField from '@/components/ContentField.vue'
import $ from "jquery"
import { useStore } from "vuex"

export default {
    components: {
        ContentField,
    },
    setup() {
        const store = useStore();
        // $.ajax({
        //     url: "http://localhost:4000/user/bot/add/",
        //     type: "post",
        //     data: {
        //         title: "Bot标题",
        //         description: "Bot描述",
        //         content: "Bot代码",
        //     },
        //     headers: {
        //         Authorization: "Bearer " + store.state.user.token,
        //     },
        //     success(resp) {
        //         console.log(resp);
        //     },
        //     error(resp) {
        //         console.log(resp);
        //     }
        // })
        // $.ajax({
        //     url: "http://localhost:4000/user/bot/remove/",
        //     type: "post",
        //     data: {
        //         bot_id: 3,
        //     },
        //     headers: {
        //         Authorization: "Bearer " + store.state.user.token,
        //     },
        //     success(resp) {
        //         console.log(resp);
        //     },
        //     error(resp) {
        //         console.log(resp);
        //     }
        // })
        // $.ajax({
        //     url: "http://localhost:4000/user/bot/update/",
        //     type: "post",
        //     data: {
        //         bot_id: 1,
        //         title: "Bot标题4",
        //         description: "Bot描述4",
        //         content: "Bot代码4",
        //     },
        //     headers: {
        //         Authorization: "Bearer " + store.state.user.token,
        //     },
        //     success(resp) {
        //         console.log(resp);
        //     },
        //     error(resp) {
        //         console.log(resp);
        //     }
        // })
        $.ajax({
            url: "http://localhost:4000/user/bot/getlist/",
            type: "get",
            headers: {
                Authorization: "Bearer " + store.state.user.token,
            },
            success(resp) {
                console.log(resp);
            },
            error(resp) {
                console.log(resp);
            }
        })
    }
}
</script>

<style scoped>

</style>