<template>
    <div>
    <header>
        <nav>
            <ul>
                <li>
                    <NuxtLink to="/about">About</NuxtLink>
                </li>
                <li>
                    <NuxtLink to="/blog">Blog</NuxtLink>
                </li>
                <li>
                    <NuxtLink to="/america">America</NuxtLink>
                </li>
                <li>
                    <NuxtLink to="/africa">Africa</NuxtLink>
                </li>
            </ul>
        </nav>
    </header>
    <slot />
</div>
    </template>
    <style scoped>
nav{
    background-color: rgb(241, 241, 241);
    padding: 10px;

}
ul{
    list-style-type: none;
    display: flex;
    justify-content: start;
    gap: 12px;
}
</style>