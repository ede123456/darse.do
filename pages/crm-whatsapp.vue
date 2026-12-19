<!-- Página de venta del CRM con WhatsApp (módulo «CRM con WhatsApp propio»).
     Todo lo que promete está hecho en Darse Pro (ver ATENCION-CLIENTE-CRM-PLAN.md
     y CRM-WHATSAPP-POR-EMPRESA-PLAN.md). La bandeja de la portada es una
     ilustración con datos inventados, no una captura con clientes reales.
     El precio no se publica: se pide por WhatsApp. -->
<template>
  <div class="crm-pagina">
    <header class="cab">
      <div class="container cab-fila">
        <NuxtLink to="/" class="marca" aria-label="Darse Pro inicio">
          <img src="/logo-symbol.svg" alt="" class="marca-logo">
          <span>Darse Pro</span>
        </NuxtLink>
        <nav class="cab-enlaces" aria-label="Secciones">
          <a href="#cliente">Tu cliente</a>
          <a href="#equipo">Tu equipo</a>
          <a href="#conectar">Conectar</a>
          <a href="#preguntas">Preguntas</a>
        </nav>
        <a class="btn btn-primary cab-btn" :href="enlacePedir" target="_blank" rel="noopener noreferrer">Quiero el CRM</a>
      </div>
    </header>

    <main>
      <!-- Portada -->
      <section class="section-shell portada">
        <div class="container portada-grid">
          <div class="portada-texto">
            <p class="eyebrow">CRM con WhatsApp · Darse Pro</p>
            <h1>Atiende a tus clientes por WhatsApp, en orden y en equipo.</h1>
            <p class="section-copy">
              Tu número de WhatsApp Business dentro de Darse Pro. Cada cliente que escribe dice qué
              necesita y qué tan urgente es, recibe su número de ticket y tu equipo lo atiende desde
              una sola bandeja, junto a su ficha y sus facturas.
            </p>
            <div class="portada-botones">
              <a class="btn btn-primary" :href="enlacePedir" target="_blank" rel="noopener noreferrer">Quiero el CRM</a>
              <a class="btn btn-secondary" href="#cliente">Ver cómo funciona</a>
            </div>
            <ul class="portada-sellos">
              <li>Tu propio número</li>
              <li>Varias personas en la misma bandeja</li>
              <li>Se conecta con Facebook en minutos</li>
            </ul>
          </div>

          <!-- Ilustración: bandeja con datos inventados -->
          <div class="bandeja" role="img" aria-label="Ilustración de la bandeja de WhatsApp de Darse Pro con tickets por prioridad">
            <div class="bandeja-lista">
              <div class="bandeja-titulo">Conversaciones</div>
              <div v-for="c in conversaciones" :key="c.ticket" class="conv" :class="{ activa: c.activa }">
                <span class="avatar" :style="{ background: c.color }">{{ c.nombre[0] }}</span>
                <div class="conv-texto">
                  <div class="conv-fila">
                    <b>{{ c.nombre }}</b>
                    <span class="hora">{{ c.hora }}</span>
                  </div>
                  <div class="conv-fila">
                    <span class="ticket">#{{ c.ticket }}</span>
                    <span class="prio" :class="c.prio">{{ c.prioTexto }}</span>
                  </div>
                </div>
              </div>
            </div>
            <div class="bandeja-chat">
              <div class="chat-cab">
                <b>María Pérez</b>
                <span class="ticket">#1027</span>
                <span class="prio urgente">Urgente</span>
                <span class="chat-motivo">Soporte</span>
              </div>
              <div class="chat-cuerpo">
                <p class="globo entra">Hola, no me deja facturar desde esta mañana</p>
                <p class="globo sale">¿En qué te podemos ayudar?</p>
                <div class="opciones"><span>Ventas</span><span class="elegida">Soporte</span><span>Pagos</span></div>
                <p class="globo sale">¿Qué tanto te afecta?</p>
                <div class="opciones"><span class="elegida">No puedo trabajar</span><span>En parte</span></div>
                <p class="globo sale">Listo. Tu ticket es el <b>#1027</b>. Te respondemos en breve.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Cómo lo vive el cliente -->
      <section id="cliente" class="section-shell">
        <div class="container">
          <UiSectionHeading
            eyebrow="Tu cliente"
            title="Escribe, elige y sabe que lo van a atender."
            description="Un menú corto antes de llegar a tu equipo: así cada caso entra clasificado y con la prioridad correcta."
          />
          <ol class="pasos reveal">
            <li v-for="(p, i) in pasosCliente" :key="p.titulo">
              <span class="n">{{ i + 1 }}</span>
              <b>{{ p.titulo }}</b>
              <p>{{ p.texto }}</p>
            </li>
          </ol>
        </div>
      </section>

      <!-- Qué recibe el equipo -->
      <section id="equipo" class="section-shell">
        <div class="container">
          <UiSectionHeading
            eyebrow="Tu equipo"
            title="Todo lo que llega, en una sola bandeja."
            description="Lo de WhatsApp, lo que piden por llamada y las horas reservadas, ordenado por prioridad y con quién lo está atendiendo."
          />
          <div class="funciones reveal">
            <article v-for="f in funciones" :key="f.titulo" class="funcion">
              <span class="funcion-ico" v-html="f.icono" />
              <h3>{{ f.titulo }}</h3>
              <p>{{ f.texto }}</p>
            </article>
          </div>
        </div>
      </section>

      <!-- Conectar -->
      <section id="conectar" class="section-shell">
        <div class="container conectar reveal">
          <div>
            <p class="eyebrow">Conectar</p>
            <h2 class="section-title">Listo en minutos, sin técnicos.</h2>
            <p class="section-copy">
              Darse es proveedor de tecnología aprobado por Meta: tu número se conecta con tu propia
              cuenta de Facebook, sin copiar claves ni configurar servidores.
            </p>
          </div>
          <ol class="conectar-pasos">
            <li v-for="(p, i) in pasosConectar" :key="p.titulo">
              <span class="n">{{ i + 1 }}</span>
              <div>
                <b>{{ p.titulo }}</b>
                <p>{{ p.texto }}</p>
              </div>
            </li>
          </ol>
        </div>
      </section>

      <!-- Preguntas -->
      <section id="preguntas" class="section-shell">
        <div class="container">
          <UiSectionHeading eyebrow="Preguntas" title="Lo que conviene saber antes." />
          <div class="preguntas reveal">
            <details v-for="p in preguntas" :key="p.q">
              <summary>{{ p.q }}</summary>
              <p>{{ p.a }}</p>
            </details>
          </div>
        </div>
      </section>

      <!-- Cierre -->
      <section class="section-shell">
        <div class="container cierre reveal">
          <h2>¿Lo quieres para tu negocio?</h2>
          <p>Escríbenos y te decimos el precio, lo activamos en tu cuenta y te acompañamos a conectar tu número.</p>
          <a class="btn cierre-btn" :href="enlacePedir" target="_blank" rel="noopener noreferrer">Pedir el CRM por WhatsApp</a>
        </div>
      </section>
    </main>

    <AppFooter />
  </div>
</template>

<script setup lang="ts">
definePageMeta({ layout: false })

const empresa = useEmpresa()

const enlacePedir = computed(
  () => `${empresa.whatsapp}?text=${encodeURIComponent('Hola, quiero información del CRM con WhatsApp de Darse Pro.')}`
)

useSeoMeta({
  title: 'CRM con WhatsApp | Darse Pro',
  description:
    'Tu número de WhatsApp Business dentro de Darse Pro: tickets con prioridad, bandeja compartida, cola de llamadas, horas reservadas y tiempos de respuesta.',
  ogTitle: 'CRM con WhatsApp | Darse Pro',
  ogDescription:
    'Atiende a tus clientes por WhatsApp en orden y en equipo: cada caso entra con motivo, prioridad y número de ticket.',
  ogType: 'website'
})

// Ilustración: nombres y números inventados.
const conversaciones = [
  { nombre: 'María Pérez', hora: '9:41', ticket: 1027, prio: 'urgente', prioTexto: 'Urgente', color: '#e8590c', activa: true },
  { nombre: 'Colmado La Esquina', hora: '9:38', ticket: 1026, prio: 'alta', prioTexto: 'Alta', color: '#417c22', activa: false },
  { nombre: 'José Rodríguez', hora: '9:20', ticket: 1024, prio: 'normal', prioTexto: 'Normal', color: '#3b6fd8', activa: false },
  { nombre: 'Farmacia Central', hora: '8:57', ticket: 1021, prio: 'baja', prioTexto: 'Baja', color: '#8a5cd0', activa: false }
]

const pasosCliente = [
  { titulo: 'Escribe a tu número', texto: 'El de tu negocio, el que ya conoce. No tiene que instalar nada.' },
  { titulo: 'Elige el motivo', texto: 'Ventas, soporte, pagos o los motivos que tú definas, con botones.' },
  { titulo: 'Dice qué tanto le afecta', texto: '«No puedo trabajar», «me afecta en parte» o «puede esperar». Eso fija la prioridad.' },
  { titulo: 'Elige cómo lo atienden', texto: 'Seguir por chat, pedir que lo llamen o reservar una hora para hablar.' },
  { titulo: 'Recibe su número de ticket', texto: 'Sabe que su caso quedó anotado y con qué número preguntar por él.' }
]

const ICO = {
  bandeja: '<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 4h16a1 1 0 0 1 1 1v14a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1V5a1 1 0 0 1 1-1Zm1 9v5h14v-5h-4a3 3 0 0 1-6 0H5Zm0-2h5.5l.5 1a1 1 0 0 0 2 0l.5-1H19V6H5v5Z"/></svg>',
  ticket: '<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M3 6a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2v3a3 3 0 0 0 0 6v3a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-3a3 3 0 0 0 0-6V6Zm6 2v2h6V8H9Zm0 6v2h6v-2H9Z"/></svg>',
  llamada: '<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M6.6 10.8a15.1 15.1 0 0 0 6.6 6.6l2.2-2.2a1 1 0 0 1 1-.25 11.4 11.4 0 0 0 3.6.57 1 1 0 0 1 1 1V20a1 1 0 0 1-1 1A17 17 0 0 1 3 4a1 1 0 0 1 1-1h3.5a1 1 0 0 1 1 1c0 1.25.2 2.45.57 3.57a1 1 0 0 1-.25 1L6.6 10.8Z"/></svg>',
  reloj: '<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 2a10 10 0 1 1 0 20 10 10 0 0 1 0-20Zm1 5h-2v6l5 3 1-1.7-4-2.3V7Z"/></svg>',
  grafica: '<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 20V10h3v10H4Zm6.5 0V4h3v16h-3ZM17 20v-7h3v7h-3Z"/></svg>',
  ficha: '<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 12a4 4 0 1 0 0-8 4 4 0 0 0 0 8Zm0 2c-4.4 0-8 2.2-8 5v1h16v-1c0-2.8-3.6-5-8-5Z"/></svg>'
}

const funciones = [
  { icono: ICO.bandeja, titulo: 'Bandeja compartida', texto: 'Varias personas atienden el mismo número. Se ve quién tiene cada conversación y nadie responde dos veces.' },
  { icono: ICO.ticket, titulo: 'Tickets con prioridad', texto: 'Cada caso tiene número, motivo y prioridad. Los urgentes suben primero y no se cierra uno sin clasificar.' },
  { icono: ICO.llamada, titulo: 'Cola de llamadas', texto: 'Quien pidió «Llámenme» espera en una sola cola por prioridad. Anotas si contestó, y a los tres intentos sale.' },
  { icono: ICO.reloj, titulo: 'Horas reservadas', texto: 'El cliente elige un turno libre desde WhatsApp y recibe un recordatorio antes de la llamada. Tu equipo también.' },
  { icono: ICO.grafica, titulo: 'Tiempos de respuesta', texto: 'Cuánto tarda tu equipo en responder y en resolver, por persona y por motivo, con aviso cuando un caso espera demasiado.' },
  { icono: ICO.ficha, titulo: 'Junto a la ficha del cliente', texto: 'Las conversaciones quedan en su historial, al lado de sus facturas y cuentas por cobrar en Darse Pro.' }
]

const pasosConectar = [
  { titulo: 'Te activamos el módulo', texto: 'Escríbenos y lo encendemos en tu cuenta de Darse Pro.' },
  { titulo: 'Pulsa «Conectar con Facebook»', texto: 'En Configuraciones → Conectar WhatsApp. Entras con tu Facebook y eliges o creas tu cuenta de WhatsApp Business y el número.' },
  { titulo: 'Escribe un PIN y listo', texto: 'Darse registra el número y lo enciende. Tus clientes ya pueden escribirte y tu equipo responder desde Darse.' }
]

const preguntas = [
  {
    q: '¿Puedo usar el número que ya tengo?',
    a: 'Sí, pero ese número deja de funcionar en la app de WhatsApp del teléfono: a partir de ahí se atiende desde Darse Pro. Si prefieres conservarlo en el teléfono, puedes conectar un número nuevo.'
  },
  {
    q: '¿Cuánto cuesta?',
    a: 'El CRM con WhatsApp es un precio fijo al mes en Darse Pro; escríbenos y te lo decimos. Aparte, Meta cobra los mensajes que tu negocio inicia con plantillas (recordatorios, avisos). Los cobra directo a la tarjeta que pongas en tu cuenta de Meta, con sus tarifas.'
  },
  {
    q: '¿Necesito tener Darse Pro?',
    a: 'Sí. El CRM es un módulo de Darse Pro: usa tus clientes, tus usuarios y tus permisos, y deja las conversaciones en la ficha de cada cliente.'
  },
  {
    q: '¿Cuántas personas pueden atender?',
    a: 'Todas las de tu cuenta a las que les des acceso al CRM. Comparten la misma bandeja y la misma cola de llamadas.'
  },
  {
    q: '¿Hay que hacer algo después de conectarlo?',
    a: 'Cada 60 días Meta pide renovar el acceso. Darse te avisa antes y lo renuevas con un clic en «Renovar con Facebook», sin que tu número deje de funcionar.'
  },
  {
    q: '¿Qué necesito para conectarlo?',
    a: 'Una cuenta de Facebook con acceso al negocio, un número que pueda recibir un código por SMS o llamada y una tarjeta para los cobros de Meta.'
  }
]

onMounted(() => {
  const items = document.querySelectorAll('.reveal')
  const observer = new IntersectionObserver((entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        entry.target.classList.add('is-visible')
        observer.unobserve(entry.target)
      }
    })
  }, { threshold: 0.15 })
  items.forEach((item) => observer.observe(item))
})
</script>

<style scoped>
.crm-pagina { display: flex; flex-direction: column; min-height: 100vh; }

/* Cabecera */
.cab { position: sticky; top: 0; z-index: 50; backdrop-filter: blur(18px); background: rgba(255,255,255,.78); border-bottom: 1px solid rgba(16,16,16,.05); }
.cab-fila { display: flex; align-items: center; gap: 1rem; min-height: 3.6rem; }
.marca { display: inline-flex; align-items: center; gap: .55rem; font-family: 'Sora', sans-serif; font-weight: 600; }
.marca-logo { width: 28px; height: 28px; }
.cab-enlaces { display: flex; gap: 1.1rem; margin-left: auto; }
.cab-enlaces a { font-size: .88rem; color: rgba(16,16,16,.75); }
.cab-enlaces a:hover { color: var(--color-green-deep); }
.cab-btn { min-height: 2.4rem; padding: .5rem 1rem; font-size: .88rem; }

/* Portada */
.portada { padding-top: 3rem; }
.portada-grid { display: grid; grid-template-columns: 1fr 1.1fr; gap: 3rem; align-items: center; }
.portada h1 { margin: 0; font-family: 'Sora', sans-serif; font-size: clamp(2.2rem, 4vw, 3.5rem); line-height: 1.06; letter-spacing: -0.02em; }
.portada-botones { display: flex; flex-wrap: wrap; gap: .75rem; margin-top: 1.6rem; }
.portada-sellos { list-style: none; padding: 0; margin: 1.6rem 0 0; display: flex; flex-wrap: wrap; gap: .5rem; }
.portada-sellos li { font-size: .8rem; font-weight: 600; color: var(--color-green-deep); background: #fff; border: 1px solid rgba(93,177,48,.22); border-radius: 999px; padding: .35rem .8rem; }

/* Bandeja ilustrada */
.bandeja { display: grid; grid-template-columns: .9fr 1.25fr; background: #fff; border-radius: var(--radius-lg); box-shadow: var(--shadow-card); overflow: hidden; border: 1px solid var(--color-border); font-size: .8rem; }
.bandeja-lista { border-right: 1px solid var(--color-border); background: var(--color-surface); }
.bandeja-titulo { padding: .9rem 1rem; font-weight: 700; border-bottom: 1px solid var(--color-border); }
.conv { display: flex; gap: .6rem; padding: .7rem .9rem; border-bottom: 1px solid var(--color-border); }
.conv.activa { background: #fff; box-shadow: inset 3px 0 0 var(--color-green); }
.avatar { width: 30px; height: 30px; border-radius: 50%; color: #fff; display: grid; place-items: center; font-weight: 700; flex: 0 0 30px; }
.conv-texto { flex: 1; min-width: 0; display: grid; gap: .2rem; }
.conv-fila { display: flex; align-items: center; justify-content: space-between; gap: .4rem; }
.conv-fila b { white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.hora { color: var(--color-muted); font-size: .72rem; }
.ticket { font-family: ui-monospace, monospace; color: var(--color-muted); font-size: .72rem; }
.prio { font-size: .68rem; font-weight: 700; padding: .1rem .45rem; border-radius: 999px; }
.prio.urgente { background: #fde4e1; color: #b42318; }
.prio.alta { background: #fff1d6; color: #9a5b00; }
.prio.normal { background: #e5eefc; color: #2b56b0; }
.prio.baja { background: #eef0ec; color: #5f645b; }
.bandeja-chat { display: flex; flex-direction: column; }
.chat-cab { display: flex; align-items: center; flex-wrap: wrap; gap: .45rem; padding: .85rem 1rem; border-bottom: 1px solid var(--color-border); }
.chat-motivo { margin-left: auto; font-size: .72rem; color: var(--color-green-deep); font-weight: 600; }
.chat-cuerpo { padding: 1rem; display: flex; flex-direction: column; gap: .5rem; background: #f4f1ea; flex: 1; }
.globo { margin: 0; max-width: 85%; padding: .5rem .7rem; border-radius: 12px; line-height: 1.35; box-shadow: 0 1px 1px rgba(0,0,0,.06); }
.globo.entra { background: #fff; align-self: flex-start; border-top-left-radius: 4px; }
.globo.sale { background: #dcf8c6; align-self: flex-end; border-top-right-radius: 4px; }
.opciones { align-self: flex-end; display: flex; flex-wrap: wrap; justify-content: flex-end; gap: .3rem; }
.opciones span { background: #fff; border-radius: 8px; padding: .3rem .55rem; color: #1a7f64; font-weight: 600; font-size: .72rem; }
.opciones span.elegida { background: #1a7f64; color: #fff; }

/* Pasos del cliente */
.pasos { list-style: none; padding: 0; margin: 2rem 0 0; display: grid; grid-template-columns: repeat(5, 1fr); gap: 1rem; }
.pasos li { background: #fff; border-radius: var(--radius-lg); padding: 1.3rem; box-shadow: var(--shadow-soft); }
.pasos b { display: block; margin-top: .7rem; font-size: .98rem; }
.pasos p { margin: .35rem 0 0; color: var(--color-muted); font-size: .86rem; line-height: 1.5; }
.n { width: 28px; height: 28px; border-radius: 9px; background: var(--color-green); color: #fff; font-size: .82rem; font-weight: 700; display: grid; place-items: center; flex: 0 0 28px; }

/* Funciones */
.funciones { display: grid; grid-template-columns: repeat(3, 1fr); gap: 1.2rem; margin-top: 2rem; }
.funcion { background: #fff; border-radius: var(--radius-lg); padding: 1.5rem; box-shadow: var(--shadow-soft); }
.funcion-ico { width: 42px; height: 42px; border-radius: 13px; background: var(--color-green-soft); display: grid; place-items: center; }
.funcion-ico :deep(svg) { width: 22px; height: 22px; fill: var(--color-green-deep); }
.funcion h3 { margin: .9rem 0 0; font-family: 'Sora', sans-serif; font-size: 1.08rem; }
.funcion p { margin: .4rem 0 0; color: var(--color-muted); font-size: .9rem; line-height: 1.55; }

/* Conectar */
.conectar { display: grid; grid-template-columns: 1fr 1fr; gap: 2.5rem; align-items: center; background: #fff; border-radius: var(--radius-xl); padding: 2.6rem; box-shadow: var(--shadow-card); }
.conectar-pasos { list-style: none; padding: 0; margin: 0; display: grid; gap: 1.1rem; }
.conectar-pasos li { display: flex; gap: .85rem; }
.conectar-pasos b { display: block; }
.conectar-pasos p { margin: .2rem 0 0; color: var(--color-muted); font-size: .9rem; line-height: 1.5; }

/* Preguntas */
.preguntas { margin-top: 1.8rem; display: grid; gap: .7rem; max-width: 860px; }
.preguntas details { background: #fff; border-radius: 18px; padding: 1rem 1.25rem; box-shadow: 0 6px 18px rgba(0,0,0,.05); }
.preguntas summary { cursor: pointer; font-weight: 600; list-style: none; display: flex; justify-content: space-between; gap: 1rem; }
.preguntas summary::-webkit-details-marker { display: none; }
.preguntas summary::after { content: '+'; color: var(--color-green-deep); font-weight: 700; }
.preguntas details[open] summary::after { content: '–'; }
.preguntas p { margin: .7rem 0 0; color: var(--color-muted); line-height: 1.6; font-size: .94rem; }

/* Cierre */
.cierre { text-align: center; background: linear-gradient(135deg, var(--color-green) 0%, var(--color-green-deep) 100%); color: #fff; border-radius: var(--radius-xl); padding: 3rem 1.5rem; }
.cierre h2 { margin: 0; font-family: 'Sora', sans-serif; font-size: clamp(1.7rem, 3vw, 2.5rem); }
.cierre p { margin: .8rem auto 1.5rem; max-width: 560px; opacity: .92; line-height: 1.6; }
.cierre-btn { background: #fff; color: var(--color-green-deep); font-weight: 600; }

@media (max-width: 1000px) {
  .portada-grid, .conectar { grid-template-columns: 1fr; }
  .pasos { grid-template-columns: repeat(2, 1fr); }
  .funciones { grid-template-columns: repeat(2, 1fr); }
}
@media (max-width: 720px) {
  .cab-enlaces { display: none; }
  .cab-btn { margin-left: auto; }
  .portada { padding-top: 1.5rem; }
  .bandeja { grid-template-columns: 1fr; }
  .bandeja-lista { display: none; }
  .pasos, .funciones { grid-template-columns: 1fr; }
  .conectar { padding: 1.6rem; }
}
</style>
