<template>
  <div
    class="min-h-screen bg-slate-950 text-slate-300 font-sans selection:bg-cyan-500 selection:text-slate-950 overflow-x-hidden">

    <div
      class="fixed top-[-10%] left-[-10%] w-[40%] h-[40%] bg-cyan-600/20 rounded-full blur-[120px] pointer-events-none">
    </div>
    <div
      class="fixed bottom-[-10%] right-[-10%] w-[40%] h-[40%] bg-purple-600/20 rounded-full blur-[120px] pointer-events-none">
    </div>

    <header v-motion-slide-bottom :initial="{ opacity: 0, y: 50 }"
      :enter="{ opacity: 1, y: 0, transition: { duration: 800 } }"
      class="container mx-auto px-6 py-32 flex flex-col items-center justify-center text-center relative z-10">
      <h1 class="text-5xl md:text-7xl font-extrabold tracking-tight mb-6 text-white">
        Erik <span
          class="text-transparent bg-clip-text bg-gradient-to-r from-cyan-400 to-purple-500 drop-shadow-[0_0_15px_rgba(34,211,238,0.4)]">Dev</span>
      </h1>
      <p class="text-lg md:text-xl text-slate-400 max-w-2xl mx-auto mb-10 leading-relaxed">
        Desenvolvedor de Software focado em criar soluções eficientes e automatizadas.
        Construindo plataformas SaaS escaláveis e ferramentas para o ecossistema digital.
      </p>
      <a href="#projetos"
        class="px-8 py-3 rounded-full bg-slate-900 border border-cyan-500/50 text-cyan-400 font-semibold hover:bg-cyan-950 hover:shadow-[0_0_20px_rgba(34,211,238,0.4)] transition-all duration-300">
        Ver Meus Projetos
      </a>
    </header>

    <section id="projetos" class="container mx-auto px-6 py-20 relative z-10">
      <div v-motion-fade-visible :initial="{ opacity: 0 }" :visible="{ opacity: 1, transition: { duration: 800 } }"
        class="flex items-center justify-center mb-16">
        <h2 class="text-3xl md:text-4xl font-bold text-white relative">
          Projetos em Destaque
          <span
            class="absolute -bottom-3 left-1/4 right-1/4 h-1 bg-gradient-to-r from-cyan-500 to-purple-500 rounded-full drop-shadow-[0_0_8px_rgba(34,211,238,0.8)]"></span>
        </h2>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 gap-10 max-w-5xl mx-auto">
        <article v-for="(project, index) in projects" :key="project.id" v-motion :initial="{ opacity: 0, y: 50 }"
          :visible="{ opacity: 1, y: 0, transition: { duration: 600, delay: index * 200 } }"
          class="group relative bg-slate-900/50 backdrop-blur-sm border border-slate-800 rounded-2xl p-8 hover:border-cyan-500/50 transition-all duration-500 hover:shadow-[0_0_30px_rgba(34,211,238,0.15)] flex flex-col h-full">
          <div
            class="absolute top-0 left-8 right-8 h-[2px] bg-gradient-to-r from-transparent via-cyan-500 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-500">
          </div>

          <div class="flex items-center justify-between mb-4">
            <h3 class="text-2xl font-bold text-white group-hover:text-cyan-400 transition-colors duration-300">
              {{ project.title }}
            </h3>
            <span class="p-2 bg-slate-800 rounded-lg text-cyan-400 border border-slate-700">
              <a :href="project.link" target="_blank" rel="noopener noreferrer"
                class="hover:text-cyan-300 transition-colors block">
                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none"
                  stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"></path>
                  <polyline points="15 3 21 3 21 9"></polyline>
                  <line x1="10" y1="14" x2="21" y2="3"></line>
                </svg>
              </a>
            </span>
          </div>

          <p class="text-slate-400 mb-6 flex-grow leading-relaxed">
            {{ project.description }}
          </p>

          <div class="flex flex-wrap gap-2 mt-auto">
            <span v-for="tech in project.technologies" :key="tech"
              class="text-xs font-medium px-3 py-1 bg-slate-950 border border-slate-800 rounded-full text-slate-300 group-hover:border-slate-700 transition-colors">
              {{ tech }}
            </span>
          </div>
        </article>
      </div>
    </section>

    <section id="sobre" class="container mx-auto px-6 py-20 relative z-10 max-w-5xl">
      <div v-motion-fade-visible class="flex items-center justify-center mb-16">
        <h2 class="text-3xl md:text-4xl font-bold text-white relative inline-block">
          Sobre Mim
          <span
            class="absolute -bottom-3 left-1/4 right-1/4 h-1 bg-gradient-to-r from-cyan-500 to-purple-500 rounded-full drop-shadow-[0_0_8px_rgba(34,211,238,0.8)]"></span>
        </h2>
      </div>

      <div
        class="flex flex-col md:flex-row items-center gap-12 bg-slate-900/40 backdrop-blur-md border border-slate-800 p-8 md:p-12 rounded-3xl shadow-2xl relative overflow-hidden">

        <div
          class="absolute -top-24 -right-24 w-48 h-48 bg-emerald-500/10 rounded-full blur-[80px] pointer-events-none">
        </div>

        <div v-motion-slide-visible-left class="relative w-48 h-48 md:w-64 md:h-64 flex-shrink-0">
          <div
            class="absolute inset-0 bg-gradient-to-tr from-cyan-500 to-purple-500 rounded-full blur-[20px] opacity-50 animate-pulse">
          </div>

          <img src="https://github.com/erikborges013.png" alt="Erik"
            class="relative w-full h-full object-cover rounded-full border-2 border-slate-800 shadow-[0_0_30px_rgba(34,211,238,0.2)] z-10" />
        </div>

        <div v-motion-slide-visible-right class="text-center md:text-left flex-1 z-10">
          <h3 class="text-3xl font-bold text-white mb-4">E aí, eu sou o Erik! 👋</h3>

          <p class="text-slate-400 leading-relaxed mb-6 text-lg">
            Sou um desenvolvedor focado em extrair o máximo do ecossistema JavaScript. Minha especialidade é transformar
            lógicas complexas em produtos reais e escaláveis.
          </p>
          <p class="text-slate-400 leading-relaxed mb-10 text-lg">
            Seja construindo interfaces modernas, arquitetando plataformas SaaS como o CardápioPró, ou criando
            automações inteligentes para ganho de escala, meu objetivo é sempre entregar soluções eficientes e de alto
            impacto.
          </p>

          <a href="https://wa.me/5513991988509?text=Fala%20Erik!%20Vim%20pelo%20seu%20portf%C3%B3lio%20e%20gostaria%20de%20trocar%20uma%20ideia."
            target="_blank" rel="noopener noreferrer"
            class="inline-flex items-center justify-center gap-3 px-8 py-4 rounded-xl bg-gradient-to-r from-emerald-500 to-emerald-700 text-white font-bold text-lg hover:from-emerald-400 hover:to-emerald-600 hover:shadow-[0_0_25px_rgba(16,185,129,0.5)] transition-all duration-300 transform hover:-translate-y-1">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none"
              stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <path
                d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z">
              </path>
            </svg>
            Me chame no WhatsApp
          </a>
        </div>
      </div>
    </section>

    <footer class="border-t border-slate-800/60 mt-10 relative z-10 bg-slate-950/50 backdrop-blur-lg">
      <div
        class="container mx-auto px-6 py-8 flex flex-col md:flex-row items-center justify-between text-slate-500 text-sm">
        <p>© {{ new Date().getFullYear() }} Erik. Todos os direitos reservados.</p>
        <div class="flex gap-4 mt-4 md:mt-0">
          <a href="https://github.com/erikborges013" class="hover:text-cyan-400 transition-colors">GitHub</a>
          <a href="https://www.linkedin.com/in/erik-borges013/"
            class="hover:text-purple-400 transition-colors">LinkedIn</a>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive } from 'vue'


interface Project {
  id: number
  title: string
  description: string
  technologies: string[]
  link?: string
}


const projects = ref<Project[]>([
  {
    id: 1,
    title: 'CardápioPró Delivery (SaaS)',
    description: 'Plataforma SaaS multi-tenant de alta performance para criação de cardápios digitais e gestão de delivery. Arquitetura serverless desenvolvida para escalabilidade, incluindo vitrine dinâmica, autenticação blindada e integração de pagamentos.',
    technologies: ['Vue 3', 'TypeScript', 'Firebase', 'Pinia', 'Stripe', 'Tailwind CSS'],
    link: 'https://cardapiodigital.vercel.app/login',
  },
  {
    id: 2,
    title: 'Bot Automation: Threads',
    description: 'Infraestrutura de automação operando 24/7 para aquisição de clientes orgânicos no Threads. Integra IA Generativa (Gemini 2.5) para criação de copy focada em conversão e automação headless para navegação autônoma e publicação.',
    technologies: ['Node.js', 'Puppeteer', 'Gemini AI', 'Node-Cron', 'Oracle Cloud'],
    link: 'https://github.com/erikborges013/bot-threads.git',
  }
])

</script>