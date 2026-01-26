<script lang="ts">
  import { onMount } from "svelte";
  import {
    getFirestore,
    collection,
    addDoc,
    getDocs,
    doc,
    deleteDoc,
    updateDoc,
    query,
    orderBy,
    serverTimestamp,
  } from "firebase/firestore";
  import app from "../../services/firebase";
  import { fade, fly } from "svelte/transition";

  const db = getFirestore(app);

  let courses: any[] = [];
  let isLoading = false;
  let isSaving = false;

  // Definimos los planes disponibles en el sistema para consistencia
  const availablePlans = ["Plan Gratis", "Método Caja Fuerte"];

  let courseData = {
    title: "",
    slug: "",
    description: "",
    color: "#0CF2F2",
    totalLessons: 0,
    isActive: true,
    requiredPlan: "Plan Gratis", // Criterio de acceso por defecto
  };

  let lessons = [{ title: "", time: "", active: true }];
  let editingId: string | null = null;

  onMount(() => {
    loadCourses();
  });

  async function loadCourses() {
    isLoading = true;
    try {
      const q = query(collection(db, "courses"), orderBy("createdAt", "desc"));
      const querySnapshot = await getDocs(q);
      courses = querySnapshot.docs.map((doc) => ({
        id: doc.id,
        ...doc.data(),
      }));
    } catch (error) {
      console.error(error);
    } finally {
      isLoading = false;
    }
  }

  function addLesson() {
    lessons = [...lessons, { title: "", time: "", active: false }];
  }

  function removeLesson(index: number) {
    lessons = lessons.filter((_, i) => i !== index);
  }

  function autoGenerateSlug() {
    if (!courseData.slug && courseData.title) {
      courseData.slug = courseData.title
        .toLowerCase()
        .replace(/[^a-z0-9]+/g, "-")
        .replace(/(^-|-$)+/g, "");
    }
  }

  async function saveCourse() {
    if (!courseData.title || !courseData.slug) {
      alert("El título y el slug son obligatorios.");
      return;
    }

    isSaving = true;
    try {
      const payload = {
        ...courseData,
        totalLessons: lessons.length,
        lessons: lessons,
        updatedAt: serverTimestamp(),
      };

      if (editingId) {
        await updateDoc(doc(db, "courses", editingId), payload);
      } else {
        await addDoc(collection(db, "courses"), {
          ...payload,
          createdAt: serverTimestamp(),
        });
      }

      resetForm();
      await loadCourses();
    } catch (error) {
      console.error(error);
    } finally {
      isSaving = false;
    }
  }

  function editCourse(course: any) {
    editingId = course.id;
    courseData = {
      title: course.title || "",
      slug: course.slug || "",
      description: course.description || "",
      color: course.color || "#0CF2F2",
      totalLessons: course.totalLessons || 0,
      isActive: course.isActive ?? true,
      requiredPlan: course.requiredPlan || "Plan Gratis",
    };

    lessons = course.lessons && course.lessons.length > 0
        ? [...course.lessons]
        : [{ title: "", time: "", active: true }];

    window.scrollTo({ top: 0, behavior: "smooth" });
  }

  async function deleteCourse(id: string) {
    if (confirm("¿Estás seguro? Esta acción no se puede deshacer.")) {
      try {
        await deleteDoc(doc(db, "courses", id));
        await loadCourses();
      } catch (error) {
        console.error(error);
      }
    }
  }

  function resetForm() {
    editingId = null;
    courseData = {
      title: "",
      slug: "",
      description: "",
      color: "#0CF2F2",
      totalLessons: 0,
      isActive: true,
      requiredPlan: "Plan Gratis",
    };
    lessons = [{ title: "", time: "", active: true }];
  }
</script>

<div class="bg-[#13151A]/60 backdrop-blur-md border border-white/5 p-6 md:p-8 rounded-2xl shadow-2xl relative overflow-hidden">
  <div class="absolute top-0 right-0 -mt-4 -mr-4 w-24 h-24 bg-green-500/10 rounded-full blur-2xl pointer-events-none"></div>
  <div class="absolute bottom-0 left-0 -mb-4 -ml-4 w-32 h-32 bg-primary/10 rounded-full blur-2xl pointer-events-none"></div>

  <div class="relative z-10 flex justify-between items-center mb-8 border-b border-white/10 pb-4">
    <div>
      <h2 class="text-2xl font-bold font-display text-white">
        <i class="fas fa-graduation-cap text-primary mr-2"></i> Gestión de Cursos
      </h2>
      <p class="text-gray-400 text-sm mt-1">Crea y administra los planes de estudio</p>
    </div>
    {#if editingId}
      <button on:click={resetForm} class="text-sm bg-red-500/10 hover:bg-red-500/20 text-red-400 font-bold px-4 py-2 rounded-lg transition-colors border border-red-500/20">
        Cancelar Edición
      </button>
    {/if}
  </div>

  <div class="grid grid-cols-1 lg:grid-cols-2 gap-8 mb-10 relative z-10">
    <div class="space-y-5 bg-[#0B0D11]/40 p-5 rounded-xl border border-white/5">
      <h3 class="text-lg font-bold text-white mb-2 flex items-center gap-2">
        <i class="fas fa-info-circle text-gray-500"></i> Datos Generales
      </h3>

      <div class="flex flex-col gap-1.5">
        <label class="text-xs font-semibold text-gray-400 uppercase tracking-wider">Título del Curso</label>
        <input type="text" bind:value={courseData.title} on:blur={autoGenerateSlug} class="w-full bg-[#13151A] border border-white/10 rounded-lg p-3 text-white outline-none focus:border-primary focus:ring-1 focus:ring-primary/50 transition-all" placeholder="Ej: Plan Cajita" />
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
        <div class="flex flex-col gap-1.5">
          <label class="text-xs font-semibold text-gray-400 uppercase tracking-wider">Slug</label>
          <input type="text" bind:value={courseData.slug} class="w-full bg-[#13151A] border border-white/10 rounded-lg p-3 text-white outline-none focus:border-primary transition-all font-mono text-xs" placeholder="plan-cajita" />
        </div>
        <div class="flex flex-col gap-1.5">
          <label class="text-xs font-semibold text-primary uppercase tracking-wider">Plan Requerido (Acceso)</label>
          <select bind:value={courseData.requiredPlan} class="w-full bg-[#13151A] border border-primary/30 rounded-lg p-3 text-white outline-none focus:border-primary transition-all appearance-none cursor-pointer">
            {#each availablePlans as plan}
              <option value={plan}>{plan}</option>
            {/each}
          </select>
        </div>
      </div>

      <div class="flex flex-col gap-1.5">
        <label class="text-xs font-semibold text-gray-400 uppercase tracking-wider">Descripción Breve</label>
        <textarea bind:value={courseData.description} class="w-full bg-[#13151A] border border-white/10 rounded-lg p-3 text-white outline-none focus:border-primary h-24 resize-none"></textarea>
      </div>

      <div class="grid grid-cols-2 gap-4 pt-2">
        <div class="flex flex-col gap-1.5">
          <label class="text-xs font-semibold text-gray-400 uppercase tracking-wider">Color del Tema</label>
          <div class="flex items-center gap-2 bg-[#13151A] border border-white/10 rounded-lg p-2">
            <input type="color" bind:value={courseData.color} class="w-8 h-8 rounded cursor-pointer bg-transparent border-0 p-0" />
            <input type="text" bind:value={courseData.color} class="w-full bg-transparent border-none text-white outline-none font-mono text-sm uppercase" />
          </div>
        </div>
        <div class="flex flex-col justify-center pt-5">
          <label class="flex items-center gap-3 cursor-pointer group">
            <div class="relative">
              <input type="checkbox" bind:checked={courseData.isActive} class="sr-only peer" />
              <div class="w-10 h-6 bg-gray-600 rounded-full peer peer-checked:bg-green-500 transition-colors"></div>
              <div class="absolute left-1 top-1 w-4 h-4 bg-white rounded-full transition-transform peer-checked:translate-x-4"></div>
            </div>
            <span class="text-sm font-medium text-gray-300 group-hover:text-white transition-colors">Público</span>
          </label>
        </div>
      </div>
    </div>

    <div class="space-y-4 bg-[#0B0D11]/40 p-5 rounded-xl border border-white/5 flex flex-col h-full">
      <div class="flex justify-between items-center mb-2">
        <h3 class="text-lg font-bold text-white flex items-center gap-2"><i class="fas fa-list-ol text-gray-500"></i> Temario</h3>
        <button on:click={addLesson} class="text-xs bg-primary/10 text-primary px-3 py-1.5 rounded-lg font-bold hover:bg-primary hover:text-[#13151A] transition-colors border border-primary/20">
          <i class="fas fa-plus"></i> Lección
        </button>
      </div>

      <div class="flex-1 overflow-y-auto pr-2 space-y-3 custom-scrollbar" style="max-height: 400px;">
        {#each lessons as lesson, i}
          <div in:fly={{ y: 10, duration: 300 }} class="bg-[#13151A] border border-white/5 p-4 rounded-xl relative group transition-all hover:border-white/20">
            <div class="absolute left-0 top-0 bottom-0 w-1 rounded-l-xl opacity-50" style={`background-color: ${courseData.color}`}></div>
            <button on:click={() => removeLesson(i)} class="absolute top-3 right-3 text-gray-500 hover:text-red-400 opacity-0 group-hover:opacity-100 transition-all"><i class="fas fa-times"></i></button>
            <span class="text-gray-400 font-bold text-[10px] uppercase tracking-wider mb-2 block">Lección {i + 1}</span>
            <div class="grid grid-cols-[1fr_70px] gap-3 mb-3">
              <input type="text" bind:value={lesson.title} placeholder="Título" class="w-full bg-transparent border-b border-white/10 p-1 text-sm text-white outline-none focus:border-primary transition-colors" />
              <input type="text" bind:value={lesson.time} placeholder="00:00" class="w-full bg-[#1A1D24] rounded border border-white/5 p-1 text-xs text-center text-gray-300 font-mono" />
            </div>
            <label class="flex items-center gap-2 cursor-pointer mt-1 w-fit">
              <div class="relative flex items-center justify-center w-4 h-4 rounded border border-gray-600 bg-[#1A1D24]">
                <input type="checkbox" bind:checked={lesson.active} class="sr-only peer" />
                <i class="fas fa-check text-[10px] text-primary opacity-0 peer-checked:opacity-100 transition-opacity"></i>
              </div>
              <span class="text-[11px] text-gray-400 group-hover:text-gray-300 transition-colors">Vista previa gratuita</span>
            </label>
          </div>
        {/each}
      </div>
    </div>
  </div>

  <button on:click={saveCourse} disabled={isSaving} class="w-full bg-primary text-[#13151A] font-bold py-4 rounded-xl transition-all hover:scale-[1.01] shadow-lg disabled:opacity-50 group">
    <span class="relative z-10 flex items-center justify-center gap-2">
      {#if isSaving} <i class="fas fa-circle-notch fa-spin"></i> Guardando... {:else if editingId} <i class="fas fa-save"></i> Actualizar {:else} <i class="fas fa-plus-circle"></i> Crear Nuevo Curso {/if}
    </span>
  </button>

  <div class="mt-14 relative z-10">
    <h3 class="text-xl font-bold text-white border-b border-white/10 pb-3 mb-6">Cursos Creados</h3>
    <div class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-5">
      {#each courses as c (c.id)}
        <div in:fade={{ duration: 300 }} class="bg-[#13151A] border border-white/10 p-5 rounded-2xl flex flex-col justify-between hover:border-white/30 transition-all relative overflow-hidden group">
          <div class="absolute top-0 left-0 w-full h-1" style={`background-color: ${c.color}`}></div>
          <div>
            <div class="flex justify-between items-start mb-3">
              <h4 class="font-bold text-lg text-white group-hover:text-primary transition-colors">{c.title}</h4>
              <div class="bg-primary/10 text-primary text-[10px] px-2 py-1 rounded font-bold uppercase">{c.requiredPlan}</div>
            </div>
            <p class="text-sm text-gray-400 line-clamp-2 mb-4">{c.description}</p>
            <div class="bg-[#1A1D24] border border-white/5 rounded-lg px-3 py-1.5 flex items-center gap-2 w-fit">
              <i class="fas fa-list-ul text-primary text-xs"></i>
              <span class="text-xs font-bold text-gray-300">{c.totalLessons || 0} Clases</span>
            </div>
          </div>
          <div class="flex gap-2 mt-6 pt-4 border-t border-white/5">
            <button on:click={() => editCourse(c)} class="flex-1 bg-white/5 text-gray-300 py-2 rounded-lg text-sm font-bold hover:bg-white/10 flex items-center justify-center gap-2"><i class="fas fa-pen text-xs"></i> Editar</button>
            <button on:click={() => deleteCourse(c.id)} class="bg-red-500/10 text-red-400 px-4 py-2 rounded-lg text-sm hover:bg-red-500 hover:text-white transition-colors"><i class="fas fa-trash"></i></button>
          </div>
        </div>
      {/each}
    </div>
  </div>
</div>