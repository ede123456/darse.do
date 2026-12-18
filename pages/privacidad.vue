<template>
  <div>
    <h1>Política de privacidad</h1>
    <p class="legal-updated">Última actualización: 18 de diciembre de 2026</p>

    <p>
      Esta política describe cómo <strong>{{ empresa.razonSocial }}</strong> recopila, usa y protege
      los datos personales de quienes utilizan <strong>Darse Pro</strong> (antes DarsePOS), sus
      aplicaciones hermanas y el sitio web darse.do, en cumplimiento de la Ley No. 172-13 sobre
      Protección de Datos de Carácter Personal y de la Ley No. 32-23 de Facturación Electrónica de la
      República Dominicana.
    </p>

    <h2>1. Responsable del tratamiento</h2>
    <p>
      {{ empresa.razonSocial }} — RNC: {{ empresa.rnc }}.<br>
      {{ empresa.direccion }}, {{ empresa.ciudad }}, {{ empresa.pais }}.<br>
      Contacto: <a :href="`mailto:${empresa.email}`">{{ empresa.email }}</a> · {{ empresa.telefono }}.
    </p>
    <p>
      Sobre los datos que cada empresa cliente registra en Darse Pro (sus clientes, proveedores,
      empleados y comprobantes), la empresa cliente es la responsable del tratamiento y
      {{ empresa.razonSocial }} actúa como encargado: los trata solo para prestar el servicio y
      según sus instrucciones.
    </p>

    <h2>2. Datos que tratamos</h2>
    <ul>
      <li>Datos de identificación y contacto de los usuarios: nombre, correo, teléfono.</li>
      <li>Datos de facturación necesarios para procesar la suscripción.</li>
      <li>
        Datos que cada empresa registra para operar: clientes, proveedores, productos, empleados y
        sus documentos.
      </li>
      <li>
        Comprobantes fiscales electrónicos (e-CF) emitidos y recibidos, con sus acuses y aprobaciones
        comerciales.
      </li>
      <li>
        El certificado digital de cada empresa para firmar sus e-CF y su clave, que se guarda cifrada.
      </li>
      <li>
        Mensajes de WhatsApp de las empresas que conectan su número a Darse Pro: teléfono y nombre de
        perfil de quien escribe, el contenido de los mensajes, los archivos enviados y los estados de
        entrega y lectura.
      </li>
      <li>
        Registros de seguridad: inicios de sesión y cambios de configuración, con usuario, fecha, IP y
        equipo.
      </li>
    </ul>
    <p>
      <strong>No almacenamos los números completos de tu tarjeta.</strong> Los pagos se procesan de
      forma segura a través de {{ empresa.procesador }}. Consulta nuestra
      <NuxtLink to="/seguridad">política de seguridad de datos</NuxtLink>.
    </p>

    <h2>3. Finalidad y base legal</h2>
    <p>
      Usamos los datos para activar y mantener la suscripción, prestar el servicio de facturación
      electrónica (firmar, enviar a la DGII, recibir y conservar los e-CF), brindar soporte, proteger
      las cuentas y cumplir obligaciones legales y fiscales. El tratamiento se basa en la ejecución
      del contrato, en obligaciones legales y, cuando corresponde, en el consentimiento.
    </p>

    <h2>4. Comprobantes fiscales y certificados digitales</h2>
    <ul>
      <li>
        Los datos de cada empresa se guardan en una base de datos separada; los de una nunca se
        mezclan con los de otra.
      </li>
      <li>
        Los e-CF se envían a la Dirección General de Impuestos Internos (DGII) y al comprador, como
        exige la ley. No se usan para ningún otro fin.
      </li>
      <li>
        El certificado digital de cada empresa se usa solo en nuestros servidores para firmar sus
        propios documentos. Ni el certificado ni su clave se envían al navegador o a las
        aplicaciones, y se eliminan a solicitud de la empresa cuando deja el servicio.
      </li>
    </ul>

    <h2>5. Mensajería por WhatsApp</h2>
    <ul>
      <li>
        Darse Pro permite a cada empresa conectar su propia cuenta de WhatsApp Business para atender
        a sus clientes desde el sistema. Para ello usamos la plataforma de WhatsApp Business de Meta
        Platforms, Inc.
      </li>
      <li>
        La empresa es la responsable de los datos de las personas que le escriben y decide cómo se
        usan. {{ empresa.razonSocial }} los trata como encargado, solo para prestar el servicio: no
        los vende ni los usa para publicidad propia o de terceros.
      </li>
      <li>
        Los mensajes se transmiten a través de Meta, que los trata según sus propias condiciones y
        su política de privacidad.
      </li>
      <li>
        Las credenciales de la cuenta de WhatsApp de cada empresa se guardan cifradas y se eliminan
        cuando la empresa desconecta su número.
      </li>
      <li>
        Si escribiste por WhatsApp a una empresa que usa Darse Pro y quieres acceder a tus datos,
        corregirlos o eliminarlos, dirígete a esa empresa. También puedes escribirnos a
        <a :href="`mailto:${empresa.email}`">{{ empresa.email }}</a> y trasladaremos tu solicitud.
      </li>
    </ul>

    <h2>6. Compartir con terceros</h2>
    <p>
      Solo compartimos datos con la DGII y los compradores (en el caso de los e-CF), con Meta
      Platforms, Inc. (cuando la empresa usa la mensajería por WhatsApp), con el procesador de
      pagos y con los proveedores de infraestructura necesarios para operar el
      servicio, bajo deberes de confidencialidad. <strong>No vendemos datos personales.</strong>
    </p>

    <h2>7. Seguridad</h2>
    <p>
      Toda comunicación viaja cifrada (HTTPS) y la base de datos se cifra en reposo. El acceso de
      cada usuario se limita a las funciones de su perfil, los intentos fallidos de inicio de sesión
      se bloquean y los eventos de seguridad quedan en una bitácora que no se puede modificar.
    </p>

    <h2>8. Conservación</h2>
    <p>
      Conservamos los datos mientras la cuenta esté activa. Los comprobantes fiscales se conservan
      durante el plazo que exige la normativa tributaria; los registros de seguridad, durante 2 años.
      Las conversaciones de WhatsApp se conservan mientras la empresa mantenga su cuenta; los
      archivos recibidos por WhatsApp se borran pasado el plazo que cada empresa configure (90 días
      si no lo cambia).
    </p>

    <h2>9. Tus derechos</h2>
    <p>
      Puedes solicitar acceso, rectificación, actualización o eliminación de tus datos escribiendo a
      <a :href="`mailto:${empresa.email}`">{{ empresa.email }}</a>. Los datos que una empresa
      cliente registró sobre ti se atienden junto con esa empresa. Los comprobantes fiscales no
      pueden eliminarse antes del plazo legal de conservación.
    </p>

    <h2>10. Cookies</h2>
    <p>
      El sitio puede usar cookies técnicas y de medición para su correcto funcionamiento y para
      entender cómo se usa. Puedes administrarlas desde tu navegador.
    </p>

    <h2>11. Cambios</h2>
    <p>
      Podemos actualizar esta política; publicaremos la versión vigente en esta página con su fecha
      de actualización.
    </p>
  </div>
</template>

<script setup lang="ts">
definePageMeta({ layout: 'legal' })
const empresa = useEmpresa()
useSeoMeta({ title: 'Política de privacidad | Darse Pro' })
</script>
