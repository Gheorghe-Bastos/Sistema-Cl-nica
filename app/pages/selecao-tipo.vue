<template>

    <main>
        <div class="flex flex-col justify-between items-center gap-10">
            <div class="flex flex-col items-center gap-2">
                <h1 class="text-5xl font-extrabold">Consultas</h1>
                <p class="text-xl">Do que você está precisando?</p>
            </div>
            <div class="grid grid-cols-2 items-center gap-4 w-full max-w-4xl">
                <UButton
                to="/agendarConsulta"
                class="flex flex-col rounded-4xl h-full w-full py-10 PX-8 transform active:scale-95 transition-all">
                <template #leading>
                        <UIcon name="ph:calendar-dots-light" size="150" />
                    </template>
                    <h1 class="text-3xl font-bold">AGENDAR CONSULTA</h1>
                    <div class="flex justify-around items-center gap-1">
                        <p class="text-xl">Marcar nova consulta</p>
                        <UIcon name="ph:hand-pointing-bold" size="25" />
                    </div>
                </UButton>

                <UButton
                    class="flex flex-col rounded-4xl h-full w-full py-10  px-8 transform active:scale-95 transition-all">
                    <template #leading>
                        <UIcon name="material-symbols-light:pinboard-unread-outline-rounded" size="150" />
                    </template>
                    <h1 class="text-3xl font-bold">CONSULTAS MARCADAS</h1>
                    <div class="flex justify-around items-center gap-1">
                        <p class="text-xl">Fazer check-in para consulta agendada</p>
                        <UIcon name="ph:hand-pointing-bold" size="25" />
                    </div>
                </UButton>
            </div>
        </div>
    </main>
</template>