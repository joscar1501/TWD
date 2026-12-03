<script lang="ts">
  import { createClient } from '@supabase/supabase-js';

  const supabaseUrl = 'https://agcdgygsjclwloryfngi.supabase.co';
  const supabaseAnonKey = 'sb_publishable_YTvJf3R56_KPB_A0GcpSzw_OQiJtMuI';
  const supabase = createClient(supabaseUrl, supabaseAnonKey);

  type Section = 'inicio' | 'equipos' | 'solicitudes' | 'perdidos' | 'sobre' | 'colaboradores';
  type Equipo = { id: number; codigo: string; nombre: string; usuario: string; sucursal: string; condicion: string; estado: string };
  type Solicitud = { id: number; asunto: string; usuario: string; tipo: string; prioridad: string; estado: string };
  type ObjetoPerdido = { id?: number; nombre: string; lugar: string; fecha: string; estado: string };
  type Aliado = { id: number; empresa: string; nombre_contacto: string; correo: string; activo: boolean; usuario_auth_id?: string | null };
  type Asignacion = {
    id: number;
    solicitud_id: number;
    instrucciones: string | null;
    compartida_en: string;
    solicitudes: { asunto: string; usuario: string; tipo: string; prioridad: string; estado: string } | null;
  };
  type Actualizacion = { id: number; asignacion_id: number; autor_auth_id: string; comentario: string; estado_trabajo: string; creado_en: string };
  type SolicitudColaborador = { id: number; nombre_completo: string; correo: string; empresa: string; tipo_servicio: string; estado: string; creado_en: string };

  let seccion = $state<Section>('inicio');
  let sesion = $state(false);
  let rolUsuario = $state('');
  let accesoLimitado = $state(false);
  let nombreUsuario = $state('');
  let correo = $state('');
  let contrasena = $state('');
  let error = $state('');
  let busqueda = $state('');
  let modalEquipo = $state(false);
  let modalSolicitud = $state(false);
  let modalPerdido = $state(false);
  let mensaje = $state('');

  // Acceso público y colaboradores
  let vistaAcceso = $state<'interno' | 'colaborador' | 'sobre' | 'registro'>('interno');
  let contenidoPublico = $state<any[]>([]);
  let cargandoPublico = $state(false);
  let correoAliado = $state('');
  let claveAliado = $state('');
  let errorAliado = $state('');
  let cargandoAliado = $state(false);
  let sesionAliado = $state(false);
  let aliado = $state<Aliado | null>(null);
  let asignaciones = $state<Asignacion[]>([]);
  let actualizaciones = $state<Actualizacion[]>([]);
  let comentarioPorAsignacion = $state<Record<number, string>>({});
  let estadoPorAsignacion = $state<Record<number, string>>({});
  let enviandoActualizacion = $state<number | null>(null);

  // Herramientas internas para compartir solicitudes
  let modalCompartir = $state(false);
  let modalNuevoAliado = $state(false);
  let solicitudesColaborador = $state<SolicitudColaborador[]>([]);
  let registroNuevo = $state({ nombre_completo: '', correo: '', empresa: '', tipo_servicio: 'Soporte técnico', contrasena: '', confirmar: '' });
  let errorRegistro = $state('');
  let cargandoRegistro = $state(false);
  let aliadoNuevo = $state({ empresa: '', nombre_contacto: '', correo: '', tipo_servicio: 'Soporte técnico' });
  let aliados = $state<Aliado[]>([]);
  let asignacionNueva = $state({ solicitud_id: '', aliado_id: '', instrucciones: '' });
  let errorCompartir = $state('');

  let equipos = $state<Equipo[]>([]);
  let solicitudes = $state<Solicitud[]>([]);
  let perdidos = $state<ObjetoPerdido[]>([]);

  let equipoNuevo = $state({ codigo: '', nombre: '', usuario: '', sucursal: '', condicion: 'Bueno', estado: 'Disponible' });
  let solicitudNueva = $state({ asunto: '', usuario: '', tipo: 'Reparación', prioridad: 'Media' });
  let perdidoNuevo = $state({ nombre: '', lugar: '', fecha: '', estado: 'Pendiente de identificar' });

  const menuCompleto = [
    { id: 'inicio', nombre: 'Resumen', icono: '⌂' },
    { id: 'equipos', nombre: 'Inventario de equipos', icono: '▣' },
    { id: 'solicitudes', nombre: 'Solicitudes técnicas', icono: '▤' },
    { id: 'perdidos', nombre: 'Objetos perdidos', icono: '⌕' },
    { id: 'sobre', nombre: 'Sobre nosotros', icono: 'ⓘ' },
    { id: 'colaboradores', nombre: 'Colaboradores', icono: '♧' }
  ];
  const menuLimitado = [
    { id: 'colaboradores', nombre: 'Colaboradores', icono: '♧' },
    { id: 'sobre', nombre: 'Sobre nosotros', icono: 'ⓘ' }
  ];
  let menu = $derived(accesoLimitado ? menuLimitado : menuCompleto);

  async function cargarDatos() {
    const { data: eq, error: eqError } = await supabase.from('equipos').select('*').order('id', { ascending: false });
    if (eqError) console.error('Error cargando equipos:', eqError.message);
    if (eq) equipos = eq;

    const { data: sol, error: solError } = await supabase.from('solicitudes').select('*').order('id', { ascending: false });
    if (solError) console.error('Error cargando solicitudes:', solError.message);
    if (sol) solicitudes = sol;

    const { data: per, error: perError } = await supabase.from('objetos_perdidos').select('*').order('id', { ascending: false });
    if (perError) console.error('Error cargando objetos perdidos:', perError.message);
    if (per) perdidos = per;
  }

  let equiposFiltrados = $derived(equipos.filter(e => Object.values(e).join(' ').toLowerCase().includes(busqueda.toLowerCase())));
  let solicitudesFiltradas = $derived(solicitudes.filter(s => Object.values(s).join(' ').toLowerCase().includes(busqueda.toLowerCase())));
  let totalBuenos = $derived(equipos.filter(e => e.condicion === 'Bueno').length);
  let totalReparacion = $derived(equipos.filter(e => e.estado === 'En reparación').length);
  let totalSustitucion = $derived(equipos.filter(e => e.estado === 'Evaluar sustitución').length);

  function notificar(texto: string) {
    mensaje = texto;
    setTimeout(() => mensaje = '', 3500);
  }

  async function cargarContenidoPublico() {
    cargandoPublico = true;
    const { data, error: publicError } = await supabase
      .from('contenido_publico')
      .select('id, titulo, descripcion, categoria, creado_en')
      .eq('publicado', true)
      .order('creado_en', { ascending: false });
    if (publicError) {
      console.error('Error cargando contenido público:', publicError.message);
      notificar('No se pudo cargar la información pública.');
    } else {
      contenidoPublico = data ?? [];
    }
    cargandoPublico = false;
  }

  async function mostrarSobreNosotros() {
    vistaAcceso = 'sobre';
    await cargarContenidoPublico();
  }

  async function iniciarSesion(event: SubmitEvent) {
    event.preventDefault();
    error = '';
    const correoLimpio = correo.trim().toLowerCase();

    const { data, error: authError } = await supabase.auth.signInWithPassword({
      email: correoLimpio,
      password: contrasena
    });

    if (authError || !data.user) {
      error = 'Correo o contraseña incorrectos. Verifica que la cuenta exista en Supabase Auth.';
      return;
    }

    let { data: perfil, error: perfilError } = await supabase
      .from('usuarios_portal')
      .select('id, correo, nombre_completo, rol')
      .eq('id', data.user.id)
      .maybeSingle();

    // Si es una cuenta aprobada agregada por el administrador, vincularla al perfil de colaborador.
    if (perfilError || !perfil || !['administrador', 'soporte', 'colaborador'].includes(perfil.rol)) {
      const { error: linkError } = await supabase.rpc('vincular_colaborador_actual');
      if (!linkError) {
        const perfilActualizado = await supabase
          .from('usuarios_portal')
          .select('id, correo, nombre_completo, rol')
          .eq('id', data.user.id)
          .maybeSingle();
        perfil = perfilActualizado.data;
        perfilError = perfilActualizado.error;
      }
    }

    if (perfilError || !perfil || !['administrador', 'soporte', 'colaborador'].includes(perfil.rol)) {
      await supabase.auth.signOut();
      error = 'Tu cuenta todavía no ha sido aprobada como colaborador o no tiene un perfil autorizado. Puedes consultar Sobre nosotros sin iniciar sesión.';
      return;
    }

    const esColaborador = perfil.rol === 'colaborador';
    if (esColaborador) {
      const { data: perfilAliado, error: aliadoError } = await supabase
        .from('aliados_externos')
        .select('id, empresa, nombre_contacto, correo, activo, usuario_auth_id')
        .eq('usuario_auth_id', data.user.id)
        .eq('activo', true)
        .maybeSingle();

      if (aliadoError || !perfilAliado) {
        await supabase.auth.signOut();
        error = 'Tu acceso como colaborador no está activo. Puedes consultar Sobre nosotros sin iniciar sesión.';
        return;
      }
      aliado = perfilAliado;
    } else {
      aliado = null;
    }

    rolUsuario = perfil.rol;
    accesoLimitado = esColaborador;
    sesion = true;
    sesionAliado = false;
    vistaAcceso = 'interno';

    nombreUsuario = perfil.nombre_completo || perfil.correo || 'Usuario';

    if (esColaborador) {
      seccion = 'colaboradores';
      await cargarAsignacionesAliado();
    } else {
      seccion = 'inicio';
      await cargarDatos();
      await Promise.all([cargarAliados(), cargarSolicitudesColaborador()]);
    }
    notificar('Bienvenido/a, ' + nombreUsuario);
  }

  async function iniciarSesionAliado(event: SubmitEvent) {
    event.preventDefault();
    errorAliado = '';
    cargandoAliado = true;

    const { data, error: authError } = await supabase.auth.signInWithPassword({
      email: correoAliado.trim().toLowerCase(),
      password: claveAliado
    });

    if (authError || !data.user) {
      errorAliado = 'Correo o contraseña incorrectos. Comprueba que la cuenta esté creada en Supabase Auth.';
      cargandoAliado = false;
      return;
    }

    const { data: perfil, error: perfilError } = await supabase
      .from('aliados_externos')
      .select('id, empresa, nombre_contacto, correo, activo, usuario_auth_id')
      .eq('usuario_auth_id', data.user.id)
      .eq('activo', true)
      .maybeSingle();

    if (perfilError || !perfil) {
      await supabase.auth.signOut();
      errorAliado = 'No existe un perfil de colaborador activo vinculado a esta cuenta.';
      cargandoAliado = false;
      return;
    }

    aliado = perfil;
    sesionAliado = true;
    sesion = false;
    await cargarAsignacionesAliado();
    cargandoAliado = false;
  }

  async function cargarAsignacionesAliado() {
    if (!aliado) return;

    const { data, error: asignacionesError } = await supabase
      .from('solicitudes_extranet')
      .select('id, solicitud_id, instrucciones, compartida_en, solicitudes(asunto, usuario, tipo, prioridad, estado)')
      .eq('aliado_id', aliado.id)
      .order('compartida_en', { ascending: false });

    if (asignacionesError) {
      console.error('Error cargando asignaciones:', asignacionesError.message);
      notificar('No se pudieron cargar las asignaciones.');
      return;
    }

    asignaciones = (data ?? []) as unknown as Asignacion[];
    const ids = asignaciones.map(a => a.id);
    if (ids.length === 0) {
      actualizaciones = [];
      return;
    }

    const { data: updates, error: updatesError } = await supabase
      .from('actualizaciones_extranet')
      .select('id, asignacion_id, autor_auth_id, comentario, estado_trabajo, creado_en')
      .in('asignacion_id', ids)
      .order('creado_en', { ascending: false });

    if (updatesError) {
      console.error('Error cargando avances:', updatesError.message);
      actualizaciones = [];
    } else {
      actualizaciones = updates ?? [];
    }
  }

  async function enviarActualizacion(asignacionId: number) {
    const comentario = (comentarioPorAsignacion[asignacionId] ?? '').trim();
    const estadoTrabajo = estadoPorAsignacion[asignacionId] || 'En proceso';
    if (!comentario) {
      notificar('Escribe un comentario antes de enviar.');
      return;
    }

    const { data: userData } = await supabase.auth.getUser();
    if (!userData.user) {
      notificar('La sesión expiró. Vuelve a iniciar sesión.');
      await cerrarSesion();
      return;
    }

    enviandoActualizacion = asignacionId;
    const { data, error: insertError } = await supabase
      .from('actualizaciones_extranet')
      .insert({
        asignacion_id: asignacionId,
        autor_auth_id: userData.user.id,
        comentario,
        estado_trabajo: estadoTrabajo
      })
      .select('id, asignacion_id, autor_auth_id, comentario, estado_trabajo, creado_en')
      .single();

    if (insertError) {
      notificar('No se pudo enviar el avance: ' + insertError.message);
    } else if (data) {
      actualizaciones = [data, ...actualizaciones];
      comentarioPorAsignacion[asignacionId] = '';
      notificar('Avance enviado correctamente.');
    }
    enviandoActualizacion = null;
  }

  async function cargarAliados() {
    const { data, error: aliadosError } = await supabase
      .from('aliados_externos')
      .select('id, empresa, nombre_contacto, correo, activo, usuario_auth_id')
      .eq('activo', true)
      .order('empresa');
    if (aliadosError) {
      notificar('No se pudieron cargar los colaboradores: ' + aliadosError.message);
      return;
    }
    aliados = data ?? [];
  }

  async function cargarSolicitudesColaborador() {
    const { data, error: solicitudesError } = await supabase
      .from('solicitudes_colaborador')
      .select('id, nombre_completo, correo, empresa, tipo_servicio, estado, creado_en')
      .eq('estado', 'Pendiente')
      .order('creado_en', { ascending: true });
    if (solicitudesError) {
      notificar('No se pudieron cargar las solicitudes de colaboradores: ' + solicitudesError.message);
      return;
    }
    solicitudesColaborador = data ?? [];
  }

  async function registrarNuevoUsuario(event: SubmitEvent) {
    event.preventDefault();
    errorRegistro = '';
    const nombre = registroNuevo.nombre_completo.trim();
    const email = registroNuevo.correo.trim().toLowerCase();
    if (registroNuevo.contrasena.length < 8) {
      errorRegistro = 'La contraseña debe tener al menos 8 caracteres.';
      return;
    }
    if (registroNuevo.contrasena !== registroNuevo.confirmar) {
      errorRegistro = 'Las contraseñas no coinciden.';
      return;
    }
    cargandoRegistro = true;
    const { data, error: signupError } = await supabase.auth.signUp({
      email,
      password: registroNuevo.contrasena,
      options: { data: { full_name: nombre } }
    });
    if (signupError || !data.user) {
      errorRegistro = signupError?.message || 'No se pudo crear la cuenta.';
      cargandoRegistro = false;
      return;
    }

    const { error: requestError } = await supabase.from('solicitudes_colaborador').insert({
      nombre_completo: nombre,
      correo: email,
      empresa: registroNuevo.empresa.trim(),
      tipo_servicio: registroNuevo.tipo_servicio,
      estado: 'Pendiente'
    });

    if (data.session) await supabase.auth.signOut();
    cargandoRegistro = false;
    if (requestError) {
      errorRegistro = 'La cuenta se creó, pero no se pudo enviar la solicitud. Contacta al administrador. Detalle: ' + requestError.message;
      return;
    }
    registroNuevo = { nombre_completo: '', correo: '', empresa: '', tipo_servicio: 'Soporte técnico', contrasena: '', confirmar: '' };
    vistaAcceso = 'interno';
    error = '';
    notificar('Registro enviado. Tu acceso como colaborador está pendiente de aprobación.');
  }

  async function guardarAliado(event: SubmitEvent) {
    event.preventDefault();
    const { error: insertError } = await supabase.from('aliados_externos').insert({
      empresa: aliadoNuevo.empresa.trim(),
      nombre_contacto: aliadoNuevo.nombre_contacto.trim(),
      correo: aliadoNuevo.correo.trim().toLowerCase(),
      tipo_servicio: aliadoNuevo.tipo_servicio,
      activo: true,
      usuario_auth_id: null
    });
    if (insertError) {
      notificar('No se pudo agregar el colaborador: ' + insertError.message);
      return;
    }
    aliadoNuevo = { empresa: '', nombre_contacto: '', correo: '', tipo_servicio: 'Soporte técnico' };
    modalNuevoAliado = false;
    await cargarAliados();
    notificar('Colaborador agregado. La persona debe registrarse con ese mismo correo para iniciar sesión.');
  }

  async function desactivarAliado(id: number) {
    const seleccionado = aliados.find(a => a.id === id);
    const { error: updateError } = await supabase.from('aliados_externos').update({ activo: false }).eq('id', id);
    if (updateError) {
      notificar('No se pudo quitar al colaborador: ' + updateError.message);
      return;
    }
    if (seleccionado?.usuario_auth_id) {
      await supabase.from('usuarios_portal').update({ rol: 'externo' }).eq('id', seleccionado.usuario_auth_id);
    }
    await cargarAliados();
    notificar('Colaborador retirado del listado y su acceso fue desactivado.');
  }

  async function aprobarSolicitudColaborador(id: number) {
    const { error: approveError } = await supabase.rpc('aprobar_solicitud_colaborador', { p_solicitud_id: id });
    if (approveError) {
      notificar('No se pudo aprobar: ' + approveError.message);
      return;
    }
    await Promise.all([cargarSolicitudesColaborador(), cargarAliados()]);
    notificar('Solicitud aprobada. La persona ya puede acceder como colaborador.');
  }

  async function rechazarSolicitudColaborador(id: number) {
    const { data: userData } = await supabase.auth.getUser();
    const { error: rejectError } = await supabase.from('solicitudes_colaborador')
      .update({ estado: 'Rechazada', revisado_en: new Date().toISOString(), revisado_por: userData.user?.id ?? null })
      .eq('id', id);
    if (rejectError) {
      notificar('No se pudo rechazar: ' + rejectError.message);
      return;
    }
    await cargarSolicitudesColaborador();
    notificar('Solicitud rechazada. La cuenta no tendrá acceso al área de colaboradores.');
  }

  async function abrirCompartir() {
    errorCompartir = '';
    asignacionNueva = { solicitud_id: '', aliado_id: '', instrucciones: '' };
    await cargarAliados();
    modalCompartir = true;
  }

  async function compartirSolicitud(event: SubmitEvent) {
    event.preventDefault();
    errorCompartir = '';
    if (!asignacionNueva.solicitud_id || !asignacionNueva.aliado_id) {
      errorCompartir = 'Selecciona una solicitud y un colaborador.';
      return;
    }

    const { error: insertError } = await supabase.from('solicitudes_extranet').insert({
      solicitud_id: Number(asignacionNueva.solicitud_id),
      aliado_id: Number(asignacionNueva.aliado_id),
      instrucciones: asignacionNueva.instrucciones.trim() || null
    });

    if (insertError) {
      errorCompartir = 'No se pudo compartir: ' + insertError.message;
      return;
    }

    modalCompartir = false;
    notificar('Solicitud compartida con el colaborador.');
  }

  async function cerrarSesion() {
    await supabase.auth.signOut();
    sesion = false;
    sesionAliado = false;
    rolUsuario = '';
    accesoLimitado = false;
    nombreUsuario = '';
    seccion = 'inicio';
    aliado = null;
    asignaciones = [];
    actualizaciones = [];
    correo = '';
    contrasena = '';
    correoAliado = '';
    claveAliado = '';
    error = '';
    errorAliado = '';
    vistaAcceso = 'interno';
  }

  async function volverAlAcceso() {
    await cerrarSesion();
  }

  async function guardarEquipo(event: SubmitEvent) {
    event.preventDefault();
    const { data, error: dbError } = await supabase.from('equipos').insert([equipoNuevo]).select();
    if (dbError) { notificar('Error: ' + dbError.message); return; }
    if (data) equipos = [...data, ...equipos];
    equipoNuevo = { codigo: '', nombre: '', usuario: '', sucursal: '', condicion: 'Bueno', estado: 'Disponible' };
    modalEquipo = false;
    notificar('Equipo registrado.');
  }

  async function guardarSolicitud(event: SubmitEvent) {
    event.preventDefault();
    const { data, error: dbError } = await supabase.from('solicitudes').insert([{ ...solicitudNueva, estado: 'Pendiente' }]).select();
    if (dbError) { notificar('Error: ' + dbError.message); return; }
    if (data) solicitudes = [...data, ...solicitudes];
    solicitudNueva = { asunto: '', usuario: '', tipo: 'Reparación', prioridad: 'Media' };
    modalSolicitud = false;
    notificar('Solicitud creada.');
  }

  async function guardarPerdido(event: SubmitEvent) {
    event.preventDefault();
    const { data, error: dbError } = await supabase.from('objetos_perdidos').insert([perdidoNuevo]).select();
    if (dbError) { notificar('Error: ' + dbError.message); return; }
    if (data) perdidos = [...data, ...perdidos];
    perdidoNuevo = { nombre: '', lugar: '', fecha: '', estado: 'Pendiente de identificar' };
    modalPerdido = false;
    notificar('Objeto registrado.');
  }

  function abrir(seccionNueva: Section) {
    if (accesoLimitado && !['colaboradores', 'sobre'].includes(seccionNueva)) {
      notificar('Tu cuenta no tiene permisos para esa sección.');
      return;
    }
    seccion = seccionNueva;
    busqueda = '';
    if (seccionNueva === 'sobre') {
      void cargarContenidoPublico();
    }
    if (seccionNueva === 'colaboradores' && accesoLimitado) {
      void cargarAsignacionesAliado();
    } else if (seccionNueva === 'colaboradores') {
      void Promise.all([cargarAliados(), cargarSolicitudesColaborador()]);
    }
  }
</script>

<svelte:head>
  <title>Centro de Soporte | Portal interno</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
</svelte:head>

{#if !sesion}
  {#if sesionAliado}
    <main class="public-page">
      <header class="public-header">
        <div class="logo"><span class="logo-mark">a</span><div>APAP<small>Colaboradores</small></div></div>
        <button class="secondary" onclick={cerrarSesion}>Cerrar sesión</button>
      </header>
      <section class="public-content">
        <span class="eyebrow">ESPACIO DE COLABORADORES</span>
        <h1>Bienvenido/a, {aliado?.nombre_contacto || aliado?.empresa}</h1>
        <p class="muted">Consulta las solicitudes que han sido asignadas a tu cuenta y registra tus avances.</p>
        {#if asignaciones.length === 0}
          <article class="panel"><h3>No tienes asignaciones pendientes</h3><p class="muted">Cuando el equipo interno comparta una solicitud contigo, aparecerá en esta sección.</p></article>
        {:else}
          <div class="assignment-list">
            {#each asignaciones as a}
              <article class="panel assignment-card">
                <div class="assignment-head">
                  <div><span class="eyebrow">SOLICITUD #{a.solicitud_id}</span><h2>{a.solicitudes?.asunto || 'Solicitud asignada'}</h2></div>
                  <span class="pill">{a.solicitudes?.estado || 'Asignada'}</span>
                </div>
                <p><strong>Usuario:</strong> {a.solicitudes?.usuario || 'No especificado'}</p>
                <p><strong>Tipo:</strong> {a.solicitudes?.tipo || 'No especificado'} · <strong>Prioridad:</strong> {a.solicitudes?.prioridad || 'No especificada'}</p>
                {#if a.instrucciones}<p><strong>Instrucciones:</strong> {a.instrucciones}</p>{/if}
                <div class="update-form">
                  <h3>Enviar avance o comentario</h3>
                  <label for={'estado-' + a.id}>Estado del trabajo</label>
                  <select id={'estado-' + a.id} value={estadoPorAsignacion[a.id] || 'En proceso'} onchange={(e) => estadoPorAsignacion[a.id] = e.currentTarget.value}>
                    <option value="Pendiente">Pendiente</option>
                    <option value="En proceso">En proceso</option>
                    <option value="En espera">En espera</option>
                    <option value="Completado">Completado</option>
                  </select>
                  <label for={'comentario-' + a.id}>Comentario</label>
                  <textarea id={'comentario-' + a.id} rows="3" bind:value={comentarioPorAsignacion[a.id]} placeholder="Describe el trabajo realizado o el avance..."></textarea>
                  <button class="primary" disabled={enviandoActualizacion === a.id} onclick={() => enviarActualizacion(a.id)}>{enviandoActualizacion === a.id ? 'Enviando...' : 'Enviar avance'}</button>
                </div>
                <div class="history">
                  <h3>Historial de avances</h3>
                  {#each actualizaciones.filter(u => u.asignacion_id === a.id) as u}
                    <div class="history-item">
                      <span class="pill">{u.estado_trabajo}</span>
                      <p>{u.comentario}</p>
                      <small>{new Date(u.creado_en).toLocaleString('es-DO')}</small>
                    </div>
                  {:else}
                    <p class="muted">Todavía no hay avances registrados.</p>
                  {/each}
                </div>
              </article>
            {/each}
          </div>
        {/if}
      </section>
    </main>
  {:else if vistaAcceso === 'sobre'}
    <main class="public-page">
      <header class="public-header">
        <div class="logo"><span class="logo-mark">a</span><div>APAP<small>Soporte tecnológico</small></div></div>
        <div class="public-actions">
          <button class="primary" onclick={() => vistaAcceso = 'interno'}>Iniciar sesión</button>
        </div>
      </header>
      <section class="public-content">
        <span class="eyebrow">APAP · INFORMACIÓN INSTITUCIONAL</span>
        <h1>Sobre nosotros</h1>
        <p class="muted">Información general y canales de orientación.</p>
        {#if cargandoPublico}
          <article class="panel">Cargando información...</article>
        {:else if contenidoPublico.length === 0}
          <article class="panel"><p>No hay información publicada en este momento.</p></article>
        {:else}
          <div class="public-grid">
            {#each contenidoPublico as item}
              <article class="panel public-card">
                {#if item.categoria}<span class="eyebrow">{item.categoria}</span>{/if}
                <h2>{item.titulo}</h2>
                <p>{item.descripcion}</p>
              </article>
            {/each}
          </div>
        {/if}
      </section>
    </main>
  {:else if vistaAcceso === 'registro'}
    <main class="login">
      <section class="login-brand">
        <div class="logo"><span class="logo-mark">a</span><div>APAP<small>Soporte tecnológico</small></div></div>
        <div class="brand-copy">
          <span class="eyebrow">SOLICITUD DE ACCESO</span>
          <h1>Registra tus datos.</h1>
          <p>El administrador revisará tu solicitud antes de habilitar el acceso al área de colaboradores.</p>
        </div>
        <small class="legal">El registro no concede acceso automáticamente.</small>
      </section>
      <section class="login-content">
        <form class="login-form" onsubmit={registrarNuevoUsuario}>
          <span class="eyebrow">NUEVO COLABORADOR</span>
          <h2>Crear cuenta y solicitar acceso</h2>
          <label for="registroNombre">Nombre completo *</label>
          <input id="registroNombre" bind:value={registroNuevo.nombre_completo} required />
          <label for="registroCorreo">Correo electrónico *</label>
          <input id="registroCorreo" type="email" bind:value={registroNuevo.correo} required />
          <label for="registroEmpresa">Empresa *</label>
          <input id="registroEmpresa" bind:value={registroNuevo.empresa} required />
          <label for="registroTipo">Tipo de servicio</label>
          <select id="registroTipo" bind:value={registroNuevo.tipo_servicio}>
            <option>Soporte técnico</option><option>Mantenimiento</option><option>Servicios tecnológicos</option><option>General</option>
          </select>
          <label for="registroClave">Contraseña (mínimo 8 caracteres) *</label>
          <input id="registroClave" type="password" bind:value={registroNuevo.contrasena} minlength="8" required />
          <label for="registroConfirmar">Confirmar contraseña *</label>
          <input id="registroConfirmar" type="password" bind:value={registroNuevo.confirmar} minlength="8" required />
          {#if errorRegistro}<p class="error">{errorRegistro}</p>{/if}
          <button class="primary full" type="submit" disabled={cargandoRegistro}>{cargandoRegistro ? 'Enviando...' : 'Enviar solicitud →'}</button>
          <button type="button" class="text-button back-button" onclick={() => { vistaAcceso = 'interno'; errorRegistro = ''; }}>Volver al inicio</button>
        </form>
      </section>
    </main>
  {:else if vistaAcceso === 'colaborador'}
    <main class="login">
      <section class="login-brand">
        <div class="logo"><span class="logo-mark">a</span><div>APAP<small>Soporte tecnológico</small></div></div>
        <div class="brand-copy">
          <span class="eyebrow">ÁREA DE COLABORADORES</span>
          <h1>Trabajemos en equipo.</h1>
          <p>Consulta las solicitudes que te han asignado y comparte el estado de tus trabajos.</p>
        </div>
        <small class="legal">Acceso protegido mediante Supabase Auth</small>
      </section>
      <section class="login-content">
        <form class="login-form" onsubmit={iniciarSesionAliado}>
          <span class="eyebrow">ACCESO DE COLABORADORES</span>
          <h2>Iniciar sesión</h2>
          <p class="muted">Utiliza la cuenta que fue vinculada a tu perfil de colaborador.</p>
          <label for="correoAliado">Correo electrónico</label>
          <input id="correoAliado" type="email" bind:value={correoAliado} placeholder="correo@empresa.com" required />
          <label for="claveAliado">Contraseña</label>
          <input id="claveAliado" type="password" bind:value={claveAliado} required />
          {#if errorAliado}<p class="error">{errorAliado}</p>{/if}
          <button class="primary full" type="submit" disabled={cargandoAliado}>{cargandoAliado ? 'Validando...' : 'Entrar a colaboradores →'}</button>
          <button type="button" class="text-button back-button" onclick={() => { vistaAcceso = 'interno'; errorAliado = ''; }}>Volver al acceso principal</button>
        </form>
      </section>
    </main>
  {:else}
    <main class="login">
      <section class="login-brand">
        <div class="logo">
          <span class="logo-mark">a</span>
          <div>APAP<small>Soporte tecnológico</small></div>
        </div>
        <div class="brand-copy">
          <span class="eyebrow">PORTAL INTERNO</span>
          <h1>La tecnología que mantiene todo en movimiento.</h1>
          <p>Gestiona equipos, solicitudes y objetos encontrados desde un solo lugar.</p>
        </div>
        <small class="legal">Seguridad verificada con base de datos</small>
      </section>
      <section class="login-content">
        <div class="login-form">
          <div class="public-actions login-links">
            <button class="text-button" onclick={mostrarSobreNosotros}>Sobre nosotros (público)</button>
            <span class="muted">Acceso a colaboradores e intranet mediante cuenta autorizada</span>
            <button type="button" class="text-button" onclick={() => { errorRegistro = ''; vistaAcceso = 'registro'; }}>Solicitar registro como colaborador</button>
          </div>
          <form onsubmit={iniciarSesion}>
            <span class="eyebrow">ACCESO RESTRINGIDO</span>
            <h2>Iniciar sesión</h2>
            <p class="muted">Introduce tus credenciales autorizadas.</p>
            <label for="correo">Correo institucional</label>
            <input id="correo" type="email" bind:value={correo} placeholder="ejemplo@empresa.com" required />
            <label for="contrasena">Contraseña</label>
            <input id="contrasena" type="password" bind:value={contrasena} required />
            {#if error}<p class="error">{error}</p>{/if}
            <button class="primary full" type="submit">Entrar al portal →</button>
          </form>
        </div>
      </section>
    </main>
  {/if}{:else}
  <div class="app">
    <aside class="sidebar">
      <div class="logo sidebar-logo">
        <span class="logo-mark">a</span>
        <div>APAP<small>Soporte tecnológico</small></div>
      </div>
      <p class="nav-label">ESPACIO DE TRABAJO</p>
      <nav>
        {#each menu as item}
          <button class:active={seccion === item.id} class="nav-item" onclick={() => abrir(item.id as Section)}>
            <span>{item.icono}</span>
            <span>{item.nombre}</span>
          </button>
        {/each}
      </nav>
      <div class="sidebar-bottom">
        <button class="logout" onclick={cerrarSesion}>↪ Cerrar sesión</button>
      </div>
    </aside>

    <main class="main">
      <header class="topbar">
        <span>Portal interno / <strong>{menu.find(m => m.id === seccion)?.nombre}</strong></span>
        <span class="online"><i></i> Conectado y verificado</span>
      </header>

      <div class="content">
        {#if seccion === 'inicio'}
          <div class="heading">
            <div>
              <span class="eyebrow">CENTRO DE CONTROL</span>
              <h1>Resumen general</h1>
              <p class="muted">Datos en tiempo real desde Supabase.</p>
            </div>
            <button class="primary action-btn" onclick={() => modalSolicitud = true}>+ Nueva solicitud</button>
          </div>

          <section class="quick-section-links">
            <button class="quick-link" onclick={() => abrir('sobre')}>
              <span class="stat-icon blue">ⓘ</span>
              <strong>Sobre nosotros</strong>
              <small>Consultar la información pública</small>
            </button>
            <button class="quick-link" onclick={() => abrir('colaboradores')}>
              <span class="stat-icon purple">♧</span>
              <strong>Colaboradores</strong>
              <small>Ver colaboradores y asignaciones</small>
            </button>
          </section>

          <section class="stats">
            <article class="stat">
              <span class="stat-icon blue">▣</span>
              <p>Equipos registrados</p>
              <strong>{equipos.length}</strong>
              <button onclick={() => abrir('equipos')}>Ver inventario →</button>
            </article>
            <article class="stat">
              <span class="stat-icon green">✓</span>
              <p>En buen estado</p>
              <strong>{totalBuenos}</strong>
            </article>
            <article class="stat">
              <span class="stat-icon orange">↻</span>
              <p>En reparación</p>
              <strong>{totalReparacion}</strong>
            </article>
            <article class="stat">
              <span class="stat-icon purple">⇄</span>
              <p>Por sustituir</p>
              <strong>{totalSustitucion}</strong>
            </article>
          </section>

          <section class="panel">
            <div class="panel-heading">
              <div><h3>Solicitudes recientes</h3></div>
              <button class="text-button" onclick={() => abrir('solicitudes')}>Ver todas →</button>
            </div>
            {#each solicitudes.slice(0, 4) as s}
              <div class="list-row">
                <div class="row-icon">▤</div>
                <div class="row-main">
                  <strong>{s.asunto}</strong>
                  <small>#{s.id} · {s.usuario} · {s.tipo}</small>
                </div>
                <span class="pill">{s.estado}</span>
              </div>
            {/each}
          </section>

        {:else if seccion === 'equipos'}
          <div class="heading">
            <h1>Inventario de equipos</h1>
            <button class="primary action-btn" onclick={() => modalEquipo = true}>+ Registrar equipo</button>
          </div>
          <div class="search">
            <span>⌕</span>
            <input bind:value={busqueda} placeholder="Buscar equipo..." />
          </div>
          <section class="panel table-panel">
            <div class="table-wrap">
              <table>
                <thead>
                  <tr><th>CÓDIGO / EQUIPO</th><th>USUARIO</th><th>SUCURSAL</th><th>CONDICIÓN</th><th>ESTADO</th></tr>
                </thead>
                <tbody>
                  {#each equiposFiltrados as e}
                    <tr>
                      <td><strong>{e.nombre}</strong><small>{e.codigo}</small></td>
                      <td>{e.usuario}</td>
                      <td>{e.sucursal}</td>
                      <td>{e.condicion}</td>
                      <td><span class="pill">{e.estado}</span></td>
                    </tr>
                  {/each}
                </tbody>
              </table>
            </div>
          </section>

        {:else if seccion === 'solicitudes'}
          <div class="heading">
            <h1>Solicitudes técnicas</h1>
            <button class="primary action-btn" onclick={() => modalSolicitud = true}>+ Nueva solicitud</button>
          </div>
          <section class="panel table-panel">
            <div class="table-wrap">
              <table>
                <thead>
                  <tr><th>ASUNTO</th><th>USUARIO</th><th>TIPO</th><th>PRIORIDAD</th><th>ESTADO</th></tr>
                </thead>
                <tbody>
                  {#each solicitudesFiltradas as s}
                    <tr>
                      <td><strong>{s.asunto}</strong></td>
                      <td>{s.usuario}</td>
                      <td>{s.tipo}</td>
                      <td>{s.prioridad}</td>
                      <td><span class="pill">{s.estado}</span></td>
                    </tr>
                  {/each}
                </tbody>
              </table>
            </div>
          </section>

        {:else if seccion === 'sobre'}
          <div class="heading">
            <div>
              <h1>Sobre nosotros</h1>
              <p class="muted">Información pública disponible para todos los visitantes.</p>
            </div>
          </div>
          {#if cargandoPublico}
            <section class="panel">Cargando información...</section>
          {:else if contenidoPublico.length === 0}
            <section class="panel"><p>No hay información publicada en este momento.</p></section>
          {:else}
            <section class="public-grid">
              {#each contenidoPublico as item}
                <article class="panel public-card">
                  {#if item.categoria}<span class="eyebrow">{item.categoria}</span>{/if}
                  <h2>{item.titulo}</h2>
                  <p>{item.descripcion}</p>
                </article>
              {/each}
            </section>
          {/if}

        {:else if seccion === 'colaboradores'}
          {#if accesoLimitado}
            <div class="heading">
              <div>
                <h1>Mis asignaciones</h1>
                <p class="muted">Bienvenido/a, {nombreUsuario}. Aquí solo aparecen las solicitudes asignadas a tu cuenta.</p>
              </div>
            </div>
            {#if asignaciones.length === 0}
              <section class="panel"><h3>No tienes asignaciones pendientes</h3><p class="muted">Cuando el equipo interno comparta una solicitud contigo, aparecerá aquí.</p></section>
            {:else}
              <div class="assignment-list">
                {#each asignaciones as a}
                  <article class="panel assignment-card">
                    <div class="assignment-head">
                      <div><span class="eyebrow">SOLICITUD #{a.solicitud_id}</span><h2>{a.solicitudes?.asunto || 'Solicitud asignada'}</h2></div>
                      <span class="pill">{a.solicitudes?.estado || 'Asignada'}</span>
                    </div>
                    <p><strong>Usuario:</strong> {a.solicitudes?.usuario || 'No especificado'}</p>
                    <p><strong>Tipo:</strong> {a.solicitudes?.tipo || 'No especificado'} · <strong>Prioridad:</strong> {a.solicitudes?.prioridad || 'No especificada'}</p>
                    {#if a.instrucciones}<p><strong>Instrucciones:</strong> {a.instrucciones}</p>{/if}
                    <div class="update-form">
                      <h3>Enviar avance o comentario</h3>
                      <label for={'estado-' + a.id}>Estado del trabajo</label>
                      <select id={'estado-' + a.id} value={estadoPorAsignacion[a.id] || 'En proceso'} onchange={(e) => estadoPorAsignacion[a.id] = e.currentTarget.value}>
                        <option value="Pendiente">Pendiente</option>
                        <option value="En proceso">En proceso</option>
                        <option value="En espera">En espera</option>
                        <option value="Completado">Completado</option>
                      </select>
                      <label for={'comentario-' + a.id}>Comentario</label>
                      <textarea id={'comentario-' + a.id} rows="3" bind:value={comentarioPorAsignacion[a.id]} placeholder="Describe el trabajo realizado o el avance..."></textarea>
                      <button class="primary" disabled={enviandoActualizacion === a.id} onclick={() => enviarActualizacion(a.id)}>{enviandoActualizacion === a.id ? 'Enviando...' : 'Enviar avance'}</button>
                    </div>
                    <div class="history">
                      <h3>Historial de avances</h3>
                      {#each actualizaciones.filter(u => u.asignacion_id === a.id) as u}
                        <div class="history-item">
                          <span class="pill">{u.estado_trabajo}</span>
                          <p>{u.comentario}</p>
                          <small>{new Date(u.creado_en).toLocaleString('es-DO')}</small>
                        </div>
                      {:else}
                        <p class="muted">Todavía no hay avances registrados.</p>
                      {/each}
                    </div>
                  </article>
                {/each}
              </div>
            {/if}
          {:else}
            <div class="heading">
              <div>
                <h1>Colaboradores</h1>
                <p class="muted">Administra colaboradores y revisa solicitudes de acceso.</p>
              </div>
              <div class="public-actions">
                <button class="secondary" onclick={() => { aliadoNuevo = { empresa: '', nombre_contacto: '', correo: '', tipo_servicio: 'Soporte técnico' }; modalNuevoAliado = true; }}>+ Agregar colaborador</button>
                <button class="primary action-btn" onclick={abrirCompartir}>Compartir solicitud</button>
              </div>
            </div>

            <section class="panel">
              <div class="panel-heading"><h3>Solicitudes para ser colaboradores</h3><span class="pill">{solicitudesColaborador.length} pendientes</span></div>
              {#each solicitudesColaborador as r}
                <div class="list-row">
                  <div class="row-main">
                    <strong>{r.nombre_completo}</strong>
                    <small>{r.correo} · {r.empresa} · {r.tipo_servicio} · {new Date(r.creado_en).toLocaleDateString('es-DO')}</small>
                  </div>
                  <div class="public-actions">
                    <button class="primary" onclick={() => aprobarSolicitudColaborador(r.id)}>Aceptar</button>
                    <button class="secondary" onclick={() => rechazarSolicitudColaborador(r.id)}>Rechazar</button>
                  </div>
                </div>
              {:else}
                <p class="muted">No hay solicitudes pendientes.</p>
              {/each}
            </section>

            <section class="panel table-panel">
              <div class="table-wrap">
                <table>
                  <thead><tr><th>EMPRESA</th><th>CONTACTO</th><th>CORREO</th><th>ESTADO</th><th>ACCIÓN</th></tr></thead>
                  <tbody>
                    {#each aliados as a}
                      <tr>
                        <td><strong>{a.empresa}</strong></td>
                        <td>{a.nombre_contacto}</td>
                        <td>{a.correo}</td>
                        <td><span class="pill">{a.activo ? 'Activo' : 'Inactivo'}</span></td>
                        <td><button class="secondary" onclick={() => desactivarAliado(a.id)}>Quitar</button></td>
                      </tr>
                    {:else}
                      <tr><td colspan="5">No hay colaboradores registrados.</td></tr>
                    {/each}
                  </tbody>
                </table>
              </div>
            </section>
          {/if}

        {:else if seccion === 'perdidos'}
          <div class="heading">
            <h1>Objetos perdidos</h1>
            <button class="primary action-btn" onclick={() => modalPerdido = true}>+ Registrar objeto</button>
          </div>
          <section class="lost-grid">
            {#each perdidos as p}
              <article class="panel lost-card">
                <h3>{p.nombre}</h3>
                <p class="muted">Lugar: {p.lugar}</p>
                <p class="muted">Fecha: {p.fecha}</p>
                <span class="pill">{p.estado}</span>
              </article>
            {/each}
          </section>
        {/if}
      </div>
    </main>
  </div>
{/if}

<!-- MODALES DE REGISTRO -->
{#if modalEquipo}
  <div class="overlay">
    <form class="modal" onsubmit={guardarEquipo}>
      <h2>Registrar equipo</h2>
      <label>Código *</label>
      <input bind:value={equipoNuevo.codigo} required />
      <label>Nombre *</label>
      <input bind:value={equipoNuevo.nombre} required />
      <label>Usuario</label>
      <input bind:value={equipoNuevo.usuario} />
      <label>Sucursal</label>
      <input bind:value={equipoNuevo.sucursal} />
      <div class="modal-actions">
        <button type="button" class="secondary" onclick={() => modalEquipo = false}>Cancelar</button>
        <button class="primary" type="submit">Guardar</button>
      </div>
    </form>
  </div>
{/if}

{#if modalSolicitud}
  <div class="overlay">
    <form class="modal" onsubmit={guardarSolicitud}>
      <h2>Nueva solicitud</h2>
      <label>Asunto *</label>
      <input bind:value={solicitudNueva.asunto} required />
      <label>Usuario *</label>
      <input bind:value={solicitudNueva.usuario} required />
      <div class="modal-actions">
        <button type="button" class="secondary" onclick={() => modalSolicitud = false}>Cancelar</button>
        <button class="primary" type="submit">Crear</button>
      </div>
    </form>
  </div>
{/if}

{#if modalPerdido}
  <div class="overlay">
    <form class="modal" onsubmit={guardarPerdido}>
      <h2>Registrar objeto</h2>
      <label>Nombre *</label>
      <input bind:value={perdidoNuevo.nombre} required />
      <label>Lugar *</label>
      <input bind:value={perdidoNuevo.lugar} required />
      <label>Fecha *</label>
      <input type="date" bind:value={perdidoNuevo.fecha} required />
      <div class="modal-actions">
        <button type="button" class="secondary" onclick={() => modalPerdido = false}>Cancelar</button>
        <button class="primary" type="submit">Guardar</button>
      </div>
    </form>
  </div>
{/if}

{#if modalNuevoAliado}
  <div class="overlay">
    <form class="modal" onsubmit={guardarAliado}>
      <h2>Agregar colaborador</h2>
      <p class="muted">Se activará el perfil. La persona deberá registrarse con el mismo correo para crear su acceso.</p>
      <label>Empresa *</label>
      <input bind:value={aliadoNuevo.empresa} required />
      <label>Nombre del contacto *</label>
      <input bind:value={aliadoNuevo.nombre_contacto} required />
      <label>Correo electrónico *</label>
      <input type="email" bind:value={aliadoNuevo.correo} required />
      <label>Tipo de servicio</label>
      <select bind:value={aliadoNuevo.tipo_servicio}>
        <option>Soporte técnico</option><option>Mantenimiento</option><option>Servicios tecnológicos</option><option>General</option>
      </select>
      <div class="modal-actions">
        <button type="button" class="secondary" onclick={() => modalNuevoAliado = false}>Cancelar</button>
        <button class="primary" type="submit">Agregar</button>
      </div>
    </form>
  </div>
{/if}

{#if modalCompartir}
  <div class="overlay">
    <form class="modal" onsubmit={compartirSolicitud}>
      <h2>Compartir solicitud</h2>
      <p class="muted">El colaborador seleccionado podrá consultar esta solicitud y enviar avances.</p>
      <label for="solicitudCompartir">Solicitud *</label>
      <select id="solicitudCompartir" bind:value={asignacionNueva.solicitud_id} required>
        <option value="">Selecciona una solicitud</option>
        {#each solicitudes as s}
          <option value={s.id}>#{s.id} · {s.asunto}</option>
        {/each}
      </select>
      <label for="aliadoCompartir">Colaborador *</label>
      <select id="aliadoCompartir" bind:value={asignacionNueva.aliado_id} required>
        <option value="">Selecciona un colaborador</option>
        {#each aliados as a}
          <option value={a.id}>{a.empresa} — {a.nombre_contacto} ({a.correo})</option>
        {/each}
      </select>
      <label for="instruccionesCompartir">Instrucciones</label>
      <textarea id="instruccionesCompartir" rows="3" bind:value={asignacionNueva.instrucciones} placeholder="Indicaciones para el colaborador..."></textarea>
      {#if errorCompartir}<p class="error">{errorCompartir}</p>{/if}
      <div class="modal-actions">
        <button type="button" class="secondary" onclick={() => modalCompartir = false}>Cancelar</button>
        <button class="primary" type="submit">Compartir solicitud</button>
      </div>
    </form>
  </div>
{/if}

{#if mensaje}
  <div class="toast">{mensaje}</div>
{/if}

<style>
  :global(*) { box-sizing: border-box; }
  :global(body) { margin: 0; font-family: Inter, system-ui, -apple-system, sans-serif; background: #f8fafc; color: #0f172a; font-size: 14px; }
  
  .login { min-height: 100vh; display: grid; grid-template-columns: 1fr 1fr; background: #fff; }
  .login-brand { padding: 40px; background: linear-gradient(135deg, #0f2b5c, #1e40af); color: #fff; display: flex; flex-direction: column; justify-content: space-between; }
  .logo { display: flex; align-items: center; gap: 10px; font-size: 20px; font-weight: 800; }
  .logo-mark { width: 35px; height: 35px; background: #2563eb; color: #fff; display: grid; place-items: center; border-radius: 6px; font-weight: bold; }
  .login-content { display: grid; place-items: center; padding: 30px; }
  .login-form { width: 100%; max-width: 380px; }
  .eyebrow { font-size: 11px; font-weight: 800; color: #2563eb; letter-spacing: 0.5px; }
  .login-brand .eyebrow { color: #93c5fd; }
  
  label { display: block; font-size: 12px; font-weight: 700; margin: 15px 0 5px; }
  input, select { width: 100%; border: 1px solid #cbd5e1; border-radius: 6px; padding: 10px; outline: none; }

  textarea { width: 100%; border: 1px solid #cbd5e1; border-radius: 6px; padding: 10px; outline: none; font: inherit; resize: vertical; }
  textarea:focus, select:focus { border-color: #2563eb; }
  button:disabled { opacity: .6; cursor: not-allowed; }
  .quick-section-links { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 14px; margin: 0 0 20px; }
  .quick-link { display: flex; flex-direction: column; align-items: flex-start; gap: 7px; text-align: left; padding: 16px; border: 1px solid #e2e8f0; border-radius: 8px; background: #fff; color: #0f172a; cursor: pointer; }
  .quick-link:hover { border-color: #93c5fd; background: #f8fbff; }
  .quick-link small { color: #64748b; }
  .public-page { min-height: 100vh; background: #f8fafc; }
  .public-header { min-height: 72px; background: #fff; border-bottom: 1px solid #e2e8f0; padding: 15px 5%; display: flex; align-items: center; justify-content: space-between; gap: 15px; }
  .public-actions { display: flex; align-items: center; gap: 12px; flex-wrap: wrap; }
  .public-content { max-width: 1100px; margin: 0 auto; padding: 45px 25px; }
  .public-content > h1 { font-size: 34px; margin: 10px 0; }
  .public-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 16px; margin-top: 25px; }
  .public-card h2 { margin: 10px 0; }
  .public-card p { line-height: 1.7; color: #475569; }
  .login-links { justify-content: flex-end; margin-bottom: 30px; }
  .back-button { display: block; margin: 18px auto 0; }
  .assignment-list { display: grid; gap: 18px; margin-top: 25px; }
  .assignment-card h2 { margin: 8px 0 15px; }
  .assignment-head { display: flex; justify-content: space-between; align-items: flex-start; gap: 15px; }
  .update-form { margin-top: 22px; padding-top: 18px; border-top: 1px solid #e2e8f0; }
  .update-form h3, .history h3 { margin: 0 0 10px; }
  .update-form .primary { margin-top: 12px; }
  .history { margin-top: 22px; padding-top: 16px; border-top: 1px solid #e2e8f0; }
  .history-item { padding: 12px 0; border-bottom: 1px solid #f1f5f9; }
  .history-item p { margin: 8px 0; }
  .history-item small { color: #64748b; }

  input:focus { border-color: #2563eb; }
  
  .primary { border: 0; border-radius: 6px; padding: 10px 15px; background: #2563eb; color: #fff; font-weight: 700; cursor: pointer; transition: background 0.2s; }
  .primary:hover { background: #1d4ed8; }
  .full { width: 100%; margin-top: 20px; }
  .error { color: #dc2626; font-size: 12px; font-weight: bold; margin-top: 10px; }
  
  .app { min-height: 100vh; display: flex; }
  .sidebar { width: 240px; background: #0f172a; color: #fff; padding: 20px; display: flex; flex-direction: column; }
  .nav-label { font-size: 10px; font-weight: 800; color: #64748b; margin: 20px 0 10px; }
  .nav-item { display: flex; gap: 10px; width: 100%; padding: 10px; background: transparent; border: 0; color: #94a3b8; border-radius: 6px; text-align: left; cursor: pointer; margin-bottom: 5px; }
  .nav-item.active, .nav-item:hover { background: #1e293b; color: #fff; }
  .sidebar-bottom { margin-top: auto; }
  .logout { background: transparent; color: #94a3b8; border: 0; cursor: pointer; padding: 10px 0; }
  
  .main { flex: 1; display: flex; flex-direction: column; }
  .topbar { height: 60px; background: #fff; border-bottom: 1px solid #e2e8f0; display: flex; justify-content: space-between; align-items: center; padding: 0 25px; }
  .online i { display: inline-block; width: 8px; height: 8px; background: #16a34a; border-radius: 50%; margin-right: 5px; }
  .content { padding: 25px; max-width: 1400px; margin: 0 auto; width: 100%; }
  
  .heading { display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px; }
  .stats { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 15px; margin-bottom: 20px; }
  .stat { background: #fff; border: 1px solid #e2e8f0; padding: 15px; border-radius: 8px; }
  .stat-icon { width: 30px; height: 30px; display: grid; place-items: center; border-radius: 6px; font-weight: bold; margin-bottom: 8px; }
  .stat button { background: transparent; border: 0; color: #2563eb; padding: 0; margin-top: 10px; cursor: pointer; font-size: 12px; font-weight: 600; }
  
  .blue { background: #eff6ff; color: #2563eb; }
  .green { background: #f0fdf4; color: #16a34a; }
  .orange { background: #fefce8; color: #ca8a04; }
  .purple { background: #f5f3ff; color: #7c3aed; }
  
  .panel { background: #fff; border: 1px solid #e2e8f0; border-radius: 8px; padding: 20px; margin-bottom: 20px; }
  .panel-heading { display: flex; justify-content: space-between; align-items: center; margin-bottom: 15px; }
  .text-button { background: transparent; border: 0; color: #2563eb; cursor: pointer; font-weight: 600; }
  
  .list-row { display: flex; align-items: center; gap: 12px; padding: 10px 0; border-top: 1px solid #f1f5f9; }
  .row-icon { width: 30px; height: 30px; background: #eff6ff; color: #2563eb; display: grid; place-items: center; border-radius: 6px; }
  .row-main { flex: 1; display: flex; flex-direction: column; }
  .pill { background: #f1f5f9; padding: 3px 8px; border-radius: 10px; font-size: 10px; font-weight: bold; color: #475569; }
  
  .search { display: flex; align-items: center; gap: 10px; background: #fff; border: 1px solid #cbd5e1; padding: 0 10px; border-radius: 6px; margin-bottom: 15px; max-width: 400px; height: 38px; }
  .search input { border: 0; outline: none; width: 100%; padding: 0; }
  
  .table-panel { padding: 0; overflow: hidden; }
  .table-wrap { overflow-x: auto; }
  table { width: 100%; border-collapse: collapse; text-align: left; }
  th { background: #f8fafc; padding: 12px; font-size: 10px; color: #64748b; border-bottom: 1px solid #e2e8f0; }
  td { padding: 12px; border-top: 1px solid #f1f5f9; }
  td small { display: block; color: #64748b; }
  
  .lost-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 15px; }
  .lost-card { background: #fff; border: 1px solid #e2e8f0; padding: 15px; border-radius: 8px; }
  
  .overlay { position: fixed; inset: 0; background: rgba(0,0,0,0.5); display: grid; place-items: center; z-index: 100; padding: 15px; }
  .modal { background: #fff; width: 100%; max-width: 450px; padding: 25px; border-radius: 8px; border-top: 4px solid #2563eb; max-height: 90vh; overflow-y: auto; }
  .modal-actions { display: flex; justify-content: flex-end; gap: 10px; margin-top: 20px; }
  .secondary { background: #fff; border: 1px solid #cbd5e1; padding: 8px 12px; border-radius: 6px; cursor: pointer; }
  
  .toast { position: fixed; right: 20px; bottom: 20px; background: #0f172a; color: #fff; padding: 12px 18px; border-radius: 6px; z-index: 200; font-size: 12px; }

  @media (max-width: 768px) {
    .login { grid-template-columns: 1fr; }
    .login-brand { display: none; }
    .app { flex-direction: column; }
    .sidebar { width: 100%; }
  }
</style>