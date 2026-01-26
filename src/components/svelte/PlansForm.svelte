<script lang="ts">
  import { onMount } from "svelte";
  import { getFirestore, collection, addDoc, getDocs, doc, deleteDoc, updateDoc, query, orderBy, serverTimestamp } from "firebase/firestore";
  import app from "../../services/firebase";
  import { fade, fly } from "svelte/transition";

  const db = getFirestore(app);
  let plans: any[] = [];
  let isLoading = false;
  let isSaving = false;

  let planData = {
    title: "",
    price: "S/. 0",
    duration: "1 mes",
    level: 1, // 1 para Cajita, 2 para Fuerte
    features: "", // Se guardará como string y lo convertiremos en array
    type: "cajita", // 'cajita' o 'fuerte' para el estilo visual
    isActive: true
  };

  let editingId: string | null = null;

  onMount(loadPlans);

  async function loadPlans() {
    isLoading = true;
    try {
      const q = query(collection(db, "plans"), orderBy("level", "asc"));
      const snap = await getDocs(q);
      plans = snap.docs.map(doc => ({ id: doc.id, ...doc.data() }));
    } catch (e) { console.error(e); } finally { isLoading = false; }
  }

  async function savePlan() {
    if (!planData.title) return alert("Título obligatorio");
    isSaving = true;
    try {
      // Convertimos el texto de features (separado por comas o saltos de línea) en un Array
      const featuresArray = planData.features.split('\n').filter(f => f.trim() !== '');
      
      const payload = {
        ...planData,
        features: featuresArray,
        updatedAt: serverTimestamp()
      };

      if (editingId) {
        await updateDoc(doc(db, "plans", editingId), payload);
      } else {
        await addDoc(collection(db, "plans"), { ...payload, createdAt: serverTimestamp() });
      }
      resetForm();
      loadPlans();
    } catch (e) { console.error(e); } finally { isSaving = false; }
  }

  function editPlan(plan: any) {
    editingId = plan.id;
    planData = {
      title: plan.title,
      price: plan.price,
      duration: plan.duration,
      level: plan.level,
      features: plan.features.join('\n'),
      type: plan.type,
      isActive: plan.isActive ?? true
    };
    window.scrollTo({ top: 0, behavior: "smooth" });
  }

  function resetForm() {
    editingId = null;
    planData = { title: "", price: "S/. 0", duration: "1 mes", level: 1, features: "", type: "cajita", isActive: true };
  }
</script>

<div class="bg-[#13151A]/60 backdrop-blur-md border border-white/5 p-6 md:p-8 rounded-2xl shadow-2xl">
  <h2 class="text-2xl font-bold text-white mb-6 flex items-center gap-2">
    <i class="fas fa-file-invoice-dollar text-primary"></i> Gestión de Planes
  </h2>

  <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 mb-8">
    <div class="space-y-4">
      <div class="flex flex-col gap-1">
        <label class="text-xs font-bold text-gray-400 uppercase">Nombre del Método</label>
        <input type="text" bind:value={planData.title} class="bg-[#1A1D24] border border-white/10 rounded-lg p-3 text-white outline-none focus:border-primary" placeholder="Método Caja Fuerte" />
      </div>

      <div class="grid grid-cols-2 gap-4">
        <div class="flex flex-col gap-1">
          <label class="text-xs font-bold text-gray-400 uppercase">Precio</label>
          <input type="text" bind:value={planData.price} class="bg-[#1A1D24] border border-white/10 rounded-lg p-3 text-white outline-none focus:border-primary" placeholder="S/. 150 x mes" />
        </div>
        <div class="flex flex-col gap-1">
          <label class="text-xs font-bold text-gray-400 uppercase">Nivel (1 o 2)</label>
          <input type="number" bind:value={planData.level} class="bg-[#1A1D24] border border-white/10 rounded-lg p-3 text-white outline-none focus:border-primary" />
        </div>
      </div>

      <div class="flex flex-col gap-1">
        <label class="text-xs font-bold text-gray-400 uppercase">Estilo Visual</label>
        <select bind:value={planData.type} class="bg-[#1A1D24] border border-white/10 rounded-lg p-3 text-white outline-none">
          <option value="cajita">Estilo Cajita (Metálico)</option>
          <option value="fuerte">Estilo Fuerte (Glow Cian)</option>
        </select>
      </div>
    </div>

    <div class="flex flex-col gap-1">
      <label class="text-xs font-bold text-gray-400 uppercase">Beneficios (Uno por línea)</label>
      <textarea bind:value={planData.features} class="bg-[#1A1D24] border border-white/10 rounded-lg p-3 text-white outline-none focus:border-primary h-full min-h-[150px] resize-none" placeholder="Acceso a todas las promociones..."></textarea>
    </div>
  </div>

  <button on:click={savePlan} disabled={isSaving} class="w-full bg-primary text-[#13151A] font-bold py-4 rounded-xl hover:scale-[1.01] transition-all disabled:opacity-50">
    {isSaving ? "Guardando..." : editingId ? "Actualizar Plan" : "Crear Nuevo Plan"}
  </button>

  <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mt-10">
    {#each plans as p}
      <div class="bg-[#1A1D24] border border-white/10 p-5 rounded-xl flex justify-between items-center">
        <div>
          <h4 class="font-bold text-white">{p.title}</h4>
          <p class="text-xs text-primary">{p.price} | Nivel {p.level}</p>
        </div>
        <div class="flex gap-2">
          <button on:click={() => editPlan(p)} class="p-2 text-gray-400 hover:text-white"><i class="fas fa-edit"></i></button>
        </div>
      </div>
    {/each}
  </div>
</div>