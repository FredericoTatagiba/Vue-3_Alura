<template>
    <footer class="rodape">
        <p class="rodape__texto">Desenvolvido durante curso de Vue 3 da Alura</p>
    </footer>
</template>

<style scoped>
    .rodape {
        background: var(--verde-escuro, #263A29);
        padding: 1.5rem 7.5rem;
        display: flex;
        justify-content: center;
        align-items: center;
    }

    .rodape__texto {
        color: var(--creme, #FFFAF3);
        font-size: 0.875rem;
    }

    @media only screen and (max-width: 1300px) {
        .rodape {
            padding: 1.5rem 3.75rem;
        }
    }

    @media only screen and (max-width: 767px) {
        .rodape {
            padding: 1.5rem;
        }
    }
</style>