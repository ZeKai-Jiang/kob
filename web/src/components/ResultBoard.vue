<template>
    <div class="result-board">
        <div class="result-board-text" v-if="$store.state.pk.loser === 'all'">
            Draw!!!
        </div>
        <div class="result-board-text" v-else-if="$store.state.pk.loser === 'A' && $store.state.pk.a_id == $store.state.user.id">
            Lost!!!
        </div>
        <div class="result-board-text" v-else-if="$store.state.pk.loser === 'B' && $store.state.pk.b_id == $store.state.user.id">
            Lost!!!
        </div>
        <div class="result-board-text" v-else>
            Win!!!
        </div>
        <div class="retult-board-btn">
            <button @click="restart" type="button" class="btn btn-warning btn-lg">再来一局</button>
        </div>
    </div>
</template>

<script>
import { useStore } from "vuex"

export default {
    setup() {
        const store = useStore();

        const restart = () => {
            store.commit("updateOpponent", {
                username: "我的对手",
                photo: "https://cdn.acwing.com/media/article/image/2022/08/09/1_1db2488f17-anonymous.png"
            });
            store.commit("updateStatus", "matching");
            store.commit("updateLoser", "none");
        }

        return {
            restart,
        }
    }
}
</script>

<style scoped>
div.result-board {
    height: 30vh;
    width: 30vw;
    background-color: rgb(50, 50, 50, 0.5);
    position: absolute;
    top: 30vh;
    left: 35vw;
}

div.result-board-text {
    text-align: center;
    color: white;
    font-size: 50px;
    font-weight: 600;
    font-style: italic;
    padding-top: 3vh;
}

div.retult-board-btn {
    text-align: center;
    padding-top: 3vh;
}
</style>