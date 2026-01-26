<script lang="ts">
  import { onMount } from "svelte";
  import { fade, fly } from "svelte/transition"; // <-- Movido al script principal
  import {
    getFirestore,
    collection,
    getDocs,
    doc,
    updateDoc,
    query,
    orderBy,
  } from "firebase/firestore";
  import app from "../../services/firebase";

  const db = getFirestore(app);

  // ── Tipos ──
  interface UserRecord {
    uid: string;
    email: string;
    displayName: string;
    role: string;
    plan: string;
    status: string;
    createdAt: string;
    inicioSuscripcion?: string;
    finSuscripcion?: string;
  }

  // ── Estado ──
  let users: UserRecord[] = [];
  let isLoading = true;
  let errorMsg = "";
  let searchQuery = "";
  let editingUser: UserRecord | null = null;
  let isSaving = false;
  let saveMsg = "";

  // ── Cargar usuarios desde Firestore ──
  onMount(async () => {
    await loadUsers();
  });

  async function loadUsers() {
    isLoading = true;
    errorMsg = "";
    try {
      const q = query(collection(db, "users"), orderBy("createdAt", "desc"));
      const snap = await getDocs(q);
      users = snap.docs.map((d) => {
        const data = d.data();
        return {
          uid:               d.id,
          email:             data.email             || "—",
          displayName:       data.displayName       || data.nombres ? `${data.nombres} ${data.apellidos || ""}`.trim() : "—",
          role:              data.role              || "user",
          plan:              data.plan              || "Plan Gratis",
          status:            data.status            || "active",
          createdAt:         data.createdAt         || "",
          inicioSuscripcion: data.inicioSuscripcion || "",
          finSuscripcion:    data.finSuscripcion    || "",
        };
      });
    } catch (e: any) {
      console.error("Error cargando usuarios:", e);
      errorMsg = "Error al cargar usuarios: " + e.message;
    } finally {
      isLoading = false;
    }
  }

  // ── Filtro de búsqueda ──
  $: filteredUsers = users.filter(
    (u) =>
      u.email.toLowerCase().includes(searchQuery.toLowerCase()) ||
      u.displayName.toLowerCase().includes(searchQuery.toLowerCase())
  );

  // ── Abrir modal de edición ──
  function openEdit(user: UserRecord) {
    editingUser = { ...user };
    saveMsg = "";
  }

  function closeEdit() {
    editingUser = null;
    saveMsg = "";
  }

  // ── Guardar cambios en Firestore ──
  async function saveUser() {
    if (!editingUser) return;
    isSaving = true;
    saveMsg = "";

    try {
      const ref = doc(db, "users", editingUser.uid);

      let updates: Record<string, any> = {
        plan:   editingUser.plan,
        status: editingUser.status,
        role:   editingUser.role,
      };

      if (
        editingUser.plan !== "Plan Gratis" &&
        editingUser.plan !== users.find((u) => u.uid === editingUser!.uid)?.plan
      ) {
        const inicio = new Date();
        const fin    = new Date();
        fin.setDate(fin.getDate() + 31);

        updates.inicioSuscripcion = inicio.toISOString().split("T")[0];
        updates.finSuscripcion    = fin.toISOString().split("T")[0];

        editingUser.inicioSuscripcion = updates.inicioSuscripcion;
        editingUser.finSuscripcion    = updates.finSuscripcion;
      }

      if (editingUser.inicioSuscripcion) updates.inicioSuscripcion = editingUser.inicioSuscripcion;
      if (editingUser.finSuscripcion)    updates.finSuscripcion    = editingUser.finSuscripcion;

      await updateDoc(ref, updates);

      users = users.map((u) =>
        u.uid === editingUser!.uid ? { ...editingUser! } : u
      );

      saveMsg = "✓ Guardado correctamente";
      setTimeout(closeEdit, 1200);
    } catch (e: any) {
      console.error("Error guardando:", e);
      saveMsg = "Error: " + e.message;
    } finally {
      isSaving = false;
    }
  }

  // ── Helpers de UI ──
  function planBadgeClass(plan: string) {
    if (plan === "Método Caja Fuerte") return "bg-amber-500/10 text-amber-400 border-amber-500/20";
    if (plan === "Método Cajita")      return "bg-primary/10 text-primary border-primary/20";
    return "bg-gray-800/50 text-gray-400 border-gray-700";
  }

  function roleBadgeClass(role: string) {
    if (role === "admin") return "bg-red-500/10 text-red-400 border-red-500/20";
    return "bg-gray-800/50 text-gray-400 border-gray-700";
  }

  function formatDate(iso: string) {
    if (!iso) return "—";
    try {
      return new Date(iso).toLocaleDateString("es-PE", {
        day: "2-digit", month: "short", year: "numeric",
      });
    } catch { return iso; }
  }
</script>

<svelte:window on:keydown={(e) => e.key === 'Escape' && editingUser && closeEdit()} />

<div class="bg-[#13151A]/60 backdrop-blur-xl border border-white/5 rounded-3xl p-8 shadow-2xl relative overflow-hidden">

  <div class="flex flex-col md:flex-row justify-between items-center mb-8 gap-6 relative z-10">
    <div>
      <h2 class="text-2xl font-display font-bold text-white mb-1">Base de Usuarios</h2>
      <p class="text-gray-400 text-xs">
        {#if isLoading}Cargando...{:else}{filteredUsers.length} usuario{filteredUsers.length !== 1 ? "s" : ""} encontrado{filteredUsers.length !== 1 ? "s" : ""}{/if}
      </p>
    </div>

    <div class="flex items-center gap-3 w-full md:w-auto">
      <div class="relative w-full md:w-72 group">
        <i class="fas fa-search absolute left-4 top-1/2 -translate-y-1/2 text-gray-500 group-hover:text-primary transition-colors"></i>
        <input
          type="text"
          bind:value={searchQuery}
          aria-label="Buscar usuario"
          placeholder="Buscar por nombre o email..."
          class="w-full bg-[#0B0D11]/80 border border-white/10 rounded-xl pl-12 pr-4 py-3 text-white placeholder-gray-500 focus:outline-none focus:border-primary/50 transition-all"
        />
      </div>

      <button
        on:click={loadUsers}
        class="p-3 rounded-xl bg-[#0B0D11] border border-white/10 text-gray-400 hover:text-primary hover:border-primary/30 transition-all"
        title="Recargar"
        aria-label="Recargar lista de usuarios"
      >
        <i class="fas fa-rotate-right"></i>
      </button>
    </div>
  </div>

  {#if errorMsg}
    <div class="bg-red-500/10 border border-red-500/20 text-red-400 text-sm px-4 py-3 rounded-lg mb-6 flex items-center gap-2">
      <i class="fas fa-exclamation-circle"></i> {errorMsg}
    </div>
  {/if}

  {#if isLoading}
    <div class="flex justify-center py-16">
      <i class="fas fa-circle-notch fa-spin text-3xl text-primary"></i>
    </div>
  {:else if filteredUsers.length === 0}
    <div class="text-center py-16 text-gray-500">
      <i class="fas fa-users text-4xl mb-4 block opacity-20"></i>
      No se encontraron usuarios.
    </div>
  {:else}
    <div class="overflow-x-auto rounded-2xl border border-white/5">
      <table class="w-full text-left border-collapse">
        <thead>
          <tr class="bg-black/20 text-gray-400 text-xs uppercase tracking-wider">
            <th class="py-4 px-5 font-bold">Usuario</th>
            <th class="py-4 px-5 font-bold">Plan</th>
            <th class="py-4 px-5 font-bold">Rol</th>
            <th class="py-4 px-5 font-bold">Suscripción</th>
            <th class="py-4 px-5 font-bold">Estado</th>
            <th class="py-4 px-5 font-bold text-right">Acción</th>
          </tr>
        </thead>
        <tbody class="divide-y divide-white/5 text-sm">
          {#each filteredUsers as user (user.uid)}
            <tr class="group hover:bg-white/[0.02] transition-colors" in:fly={{ y: 6, duration: 300 }}>
              <td class="py-4 px-5">
                <div class="flex items-center gap-3">
                  <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-gray-800 to-black border border-white/10 flex items-center justify-center font-bold text-white text-sm flex-shrink-0">
                    {user.displayName !== "—" ? user.displayName.charAt(0).toUpperCase() : user.email.charAt(0).toUpperCase()}
                  </div>
                  <div>
                    <p class="text-white font-semibold group-hover:text-primary transition-colors truncate max-w-[160px]">
                      {user.displayName}
                    </p>
                    <p class="text-gray-500 text-xs font-mono truncate max-w-[160px]">{user.email}</p>
                  </div>
                </div>
              </td>
              <td class="py-4 px-5">
                <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg border text-[10px] font-bold uppercase tracking-wide {planBadgeClass(user.plan)}">
                  {#if user.plan === "Método Caja Fuerte"}<i class="fas fa-crown text-[8px]"></i>{/if}
                  {#if user.plan === "Método Cajita"}<i class="fas fa-star text-[8px]"></i>{/if}
                  {user.plan}
                </span>
              </td>
              <td class="py-4 px-5">
                <span class="inline-flex px-2.5 py-1 rounded-lg border text-[10px] font-bold uppercase tracking-wide {roleBadgeClass(user.role)}">
                  {user.role}
                </span>
              </td>
              <td class="py-4 px-5">
                {#if user.inicioSuscripcion}
                  <p class="text-gray-400 text-xs">{formatDate(user.inicioSuscripcion)}</p>
                  <p class="text-gray-600 text-xs">→ {formatDate(user.finSuscripcion ?? "")}</p>
                {:else}
                  <span class="text-gray-600 text-xs">—</span>
                {/if}
              </td>
              <td class="py-4 px-5">
                <div class="flex items-center gap-2">
                  <span class="w-2 h-2 rounded-full {user.status === 'active' ? 'bg-green-500 shadow-[0_0_6px_rgba(34,197,94,0.5)]' : 'bg-red-500'}"></span>
                  <span class="text-xs font-medium {user.status === 'active' ? 'text-green-400' : 'text-red-400'}">
                    {user.status === "active" ? "Activo" : "Inactivo"}
                  </span>
                </div>
              </td>
              <td class="py-4 px-5 text-right">
                <button
                  on:click={() => openEdit(user)}
                  class="w-8 h-8 rounded-lg bg-black/20 hover:bg-primary/20 hover:text-primary text-gray-400 transition-all flex items-center justify-center border border-white/5 hover:border-primary/20 ml-auto"
                  title="Editar usuario"
                  aria-label="Editar usuario"
                >
                  <i class="fas fa-pen-to-square text-xs"></i>
                </button>
              </td>
            </tr>
          {/each}
        </tbody>
      </table>
    </div>
  {/if}
</div>

{#if editingUser}
  <div
    class="fixed inset-0 bg-black/60 backdrop-blur-md flex items-center justify-center z-50 p-4"
    transition:fade={{ duration: 200 }}
    on:click|self={closeEdit}
  >
    <div
      class="bg-[#13151A] border border-white/10 rounded-2xl w-full max-w-md shadow-[0_0_50px_rgba(0,0,0,0.5)] overflow-hidden relative"
      in:fly={{ y: 20, duration: 300 }}
      role="dialog"
      aria-modal="true"
    >
      <div class="absolute top-0 inset-x-0 h-1 bg-gradient-to-r from-primary via-purple-500 to-primary"></div>

      <div class="p-8">
        <div class="flex justify-between items-start mb-6">
          <h3 class="text-xl font-display font-bold text-white flex items-center gap-2">
            <i class="fas fa-user-edit text-primary/50"></i> Editar Usuario
          </h3>
          <button on:click={closeEdit} class="text-gray-500 hover:text-white transition-colors" aria-label="Cerrar modal">
            <i class="fas fa-times"></i>
          </button>
        </div>

        <div class="bg-black/20 rounded-xl p-3 mb-5 border border-white/5">
          <p class="text-white font-semibold text-sm">{editingUser.displayName}</p>
          <p class="text-gray-500 text-xs font-mono">{editingUser.email}</p>
          <p class="text-gray-600 text-xs mt-1">UID: {editingUser.uid}</p>
        </div>

        <div class="space-y-4">
          <div>
            <label for="select-plan" class="block text-gray-400 text-xs font-bold uppercase tracking-wider mb-2">Plan de Suscripción</label>
            <div class="relative">
              <select
                id="select-plan"
                bind:value={editingUser.plan}
                class="w-full bg-[#0B0D11] text-white rounded-xl px-4 py-3 border border-white/10 focus:border-primary/50 focus:outline-none appearance-none cursor-pointer hover:border-white/20 transition-colors"
              >
                <option value="Plan Gratis">Plan Gratis</option>
                <option value="Método Cajita">Método Cajita</option>
                <option value="Método Caja Fuerte">Método Caja Fuerte</option>
              </select>
              <i class="fas fa-chevron-down absolute right-4 top-1/2 -translate-y-1/2 text-gray-600 pointer-events-none"></i>
            </div>
            <p class="text-gray-600 text-xs mt-1">
              Al cambiar a un plan de pago se calculan 31 días automáticamente.
            </p>
          </div>

          <div class="grid grid-cols-2 gap-3">
            <div>
              <label for="input-inicio" class="block text-gray-400 text-xs font-bold uppercase tracking-wider mb-2">Inicio suscripción</label>
              <input
                id="input-inicio"
                type="date"
                bind:value={editingUser.inicioSuscripcion}
                class="w-full bg-[#0B0D11] text-white rounded-xl px-3 py-2.5 border border-white/10 focus:border-primary/50 focus:outline-none text-sm"
              />
            </div>
            <div>
              <label for="input-fin" class="block text-gray-400 text-xs font-bold uppercase tracking-wider mb-2">Fin suscripción</label>
              <input
                id="input-fin"
                type="date"
                bind:value={editingUser.finSuscripcion}
                class="w-full bg-[#0B0D11] text-white rounded-xl px-3 py-2.5 border border-white/10 focus:border-primary/50 focus:outline-none text-sm"
              />
            </div>
          </div>

          <div>
            <label for="select-role" class="block text-gray-400 text-xs font-bold uppercase tracking-wider mb-2">Rol</label>
            <div class="relative">
              <select
                id="select-role"
                bind:value={editingUser.role}
                class="w-full bg-[#0B0D11] text-white rounded-xl px-4 py-3 border border-white/10 focus:border-primary/50 focus:outline-none appearance-none cursor-pointer hover:border-white/20 transition-colors"
              >
                <option value="user">user</option>
                <option value="admin">admin</option>
              </select>
              <i class="fas fa-chevron-down absolute right-4 top-1/2 -translate-y-1/2 text-gray-600 pointer-events-none"></i>
            </div>
          </div>

          <div>
            <label for="select-status" class="block text-gray-400 text-xs font-bold uppercase tracking-wider mb-2">Estado</label>
            <div class="relative">
              <select
                id="select-status"
                bind:value={editingUser.status}
                class="w-full bg-[#0B0D11] text-white rounded-xl px-4 py-3 border border-white/10 focus:border-primary/50 focus:outline-none appearance-none cursor-pointer"
              >
                <option value="active">Activo</option>
                <option value="inactive">Inactivo</option>
              </select>
              <i class="fas fa-chevron-down absolute right-4 top-1/2 -translate-y-1/2 text-gray-600 pointer-events-none"></i>
            </div>
          </div>
        </div>

        {#if saveMsg}
          <div class="mt-4 text-sm px-4 py-2.5 rounded-lg {saveMsg.startsWith('✓') ? 'bg-green-500/10 text-green-400 border border-green-500/20' : 'bg-red-500/10 text-red-400 border border-red-500/20'}">
            {saveMsg}
          </div>
        {/if}

        <div class="flex justify-end gap-3 mt-6 pt-5 border-t border-white/5">
          <button
            on:click={closeEdit}
            class="px-5 py-2.5 rounded-xl text-gray-400 hover:text-white hover:bg-white/5 transition-all text-sm font-medium"
          >
            Cancelar
          </button>
          <button
            on:click={saveUser}
            disabled={isSaving}
            class="px-6 py-2.5 rounded-xl bg-primary text-black font-bold hover:bg-white transition-all shadow-[0_0_20px_rgba(12,242,242,0.2)] text-sm disabled:opacity-50 disabled:cursor-not-allowed"
          >
            {#if isSaving}
              <i class="fas fa-circle-notch fa-spin mr-2"></i> Guardando...
            {:else}
              Guardar Cambios
            {/if}
          </button>
        </div>
      </div>
    </div>
  </div>
{/if}