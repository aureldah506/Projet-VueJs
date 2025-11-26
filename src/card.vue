<template>
    <article class="card">
        <header class="card_header">
            <slot name="header" />
        </header>
        <section class="card_body">
            <slot />
        </section>
        <footer class="card_footer">
            <slot name="footer" />
        </footer>
    </article>
</template>

<style scoped>
.card {
    border: 1px solid #ccc;
    border-radius: 8px;
    padding: 16px;
    margin: 10px;
    background-color: #fff;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}
.card_header, .card_footer {
    background-color: #f5f5f5;  
    padding: 8px;
    border-radius: 4px;
    margin-bottom: 12px;
    font-weight: bold;
}
.card_body {
    padding: 8px;
}
.card_footer {
    margin-top: 12px;
}
</style>