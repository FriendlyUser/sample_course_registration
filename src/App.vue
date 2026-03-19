<script setup lang="ts">
import { ref, computed } from 'vue';
import { 
  Search, 
  Calendar, 
  BookMarked, 
  AlertTriangle, 
  ListTodo, 
  Settings, 
  HelpCircle, 
  Bell, 
  X, 
  GraduationCap, 
  MapPin, 
  CheckCircle, 
  Info,
  ChevronRight,
  ShoppingCart,
  User,
  ArrowLeft,
  Cloud as CloudDone,
  BadgeCheck as Verified
} from 'lucide-vue-next';

// --- State ---
const currentScreen = ref('search'); // 'search', 'schedule', 'registration'
const showCourseDetail = ref(false);
const selectedCourse = ref(null);

const draftCourses = ref([
  { id: 'CS-301', name: 'Algorithms', credits: 3.0, status: 'In Progress' },
  { id: 'MATH-210', name: 'Calculus II', credits: 4.0, status: 'Enrolled' }
]);

const courses = [
  {
    id: 'CS-301',
    code: 'CS-301',
    name: 'Introduction to Artificial Intelligence',
    professor: 'Dr. Elena Vance',
    schedule: 'T/R 10:00 AM - 11:30 AM',
    credits: 3.0,
    status: 'OPEN',
    color: '#00639a'
  },
  {
    id: 'MATH-210',
    code: 'MATH-210',
    name: 'Multivariable Calculus II',
    professor: 'Prof. James Sterling',
    schedule: 'M/W/F 9:00 AM - 10:00 AM',
    credits: 4.0,
    status: 'WAITLISTED (2)',
    color: '#fabd00'
  },
  {
    id: 'HIST-112',
    code: 'HIST-112',
    name: 'Modern European History',
    professor: 'Dr. Sarah Jenkins',
    schedule: 'M/W 1:30 PM - 3:00 PM',
    credits: 3.0,
    status: 'OPEN',
    color: '#00639a'
  }
];

const sections = [
  { id: '001', professor: 'Dr. Sarah Smith', role: 'Tenured Professor', days: 'Mon, Wed, Fri', time: '10:00 AM — 11:15 AM', location: 'Science Hall 302', capacity: '15/30', status: 'Seats Open', color: '#00639a', progress: 50 },
  { id: '002', professor: 'Prof. James Miller', role: 'Lead Instructor', days: 'Tue, Thu', time: '01:30 PM — 02:45 PM', location: 'Tech Center 104', capacity: '28/30', status: 'Waitlist Only', color: '#fabd00', progress: 95 },
  { id: '003', professor: 'Dr. Anita Vance', role: 'Department Chair', days: 'Mon, Wed', time: '04:00 PM — 05:15 PM', location: 'Main Hall 201', capacity: '5/25', status: 'Seats Open', color: '#00639a', progress: 20 }
];

// --- Methods ---
const openCourse = (course) => {
  selectedCourse.value = course;
  showCourseDetail.value = true;
};

const closeCourse = () => {
  showCourseDetail.value = false;
};

const setScreen = (screen) => {
  currentScreen.value = screen;
};

const totalCredits = computed(() => {
  return draftCourses.value.reduce((acc, c) => acc + c.credits, 0);
});

</script>

<template>
  <div class="min-h-screen bg-[#f8f9fa] text-[#191c1d] font-body antialiased">
    <!-- Top Navigation Bar -->
    <nav class="fixed top-0 w-full z-50 bg-white/80 backdrop-blur-xl shadow-[0_2px_15px_-3px_rgba(0,0,0,0.07)] flex items-center justify-between px-8 h-16">
      <div class="flex items-center gap-8">
        <span class="text-xl font-bold text-[#000666] tracking-tighter font-headline">Academic Architect</span>
        <div class="hidden md:flex items-center gap-6 font-headline font-semibold tracking-tight text-slate-500">
          <button @click="setScreen('search')" :class="{'text-[#000666] border-b-2 border-[#000666] pb-1': currentScreen === 'search'}" class="hover:text-[#000666] transition-colors">Search</button>
          <button @click="setScreen('schedule')" :class="{'text-[#000666] border-b-2 border-[#000666] pb-1': currentScreen === 'schedule'}" class="hover:text-[#000666] transition-colors">Schedule</button>
          <button @click="setScreen('registration')" :class="{'text-[#000666] border-b-2 border-[#000666] pb-1': currentScreen === 'registration'}" class="hover:text-[#000666] transition-colors">Registration</button>
        </div>
      </div>
      <div class="flex items-center gap-4">
        <button class="p-2 hover:bg-slate-50 rounded-full transition-colors">
          <Bell class="w-5 h-5 text-[#000666]" />
        </button>
        <div class="flex items-center gap-3 pl-4 border-l border-slate-200">
          <div class="text-right hidden sm:block">
            <p class="text-xs font-bold font-headline">Alex Rivera</p>
            <p class="text-[10px] text-slate-500 uppercase tracking-wider">Junior • CS</p>
          </div>
          <div class="h-8 w-8 rounded-full bg-slate-200 overflow-hidden border border-slate-200">
            <img src="https://picsum.photos/seed/student/100/100" alt="Profile" class="w-full h-full object-cover" />
          </div>
        </div>
      </div>
    </nav>

    <!-- Side Navigation Bar (Desktop) -->
    <aside class="hidden lg:flex h-screen w-72 fixed left-0 top-0 pt-16 flex-col p-4 space-y-2 bg-slate-100">
      <div class="px-4 py-6">
        <h2 class="font-headline font-bold text-lg text-[#000666]">Schedule Draft</h2>
        <p class="text-slate-500 text-xs">Fall Semester 2024</p>
      </div>
      <nav class="flex-1 space-y-1">
        <a href="#" class="flex items-center gap-3 px-4 py-3 bg-white text-[#000666] font-semibold rounded-lg shadow-sm transition-transform hover:translate-x-1">
          <Calendar class="w-5 h-5" />
          <span class="text-sm">Current Draft</span>
        </a>
        <a href="#" class="flex items-center gap-3 px-4 py-3 text-slate-600 hover:bg-slate-200 rounded-lg transition-transform hover:translate-x-1">
          <BookMarked class="w-5 h-5" />
          <span class="text-sm">Saved Courses</span>
        </a>
        <a href="#" class="flex items-center gap-3 px-4 py-3 text-slate-600 hover:bg-slate-200 rounded-lg transition-transform hover:translate-x-1">
          <AlertTriangle class="w-5 h-5" />
          <span class="text-sm">Conflicts</span>
          <span v-if="currentScreen === 'schedule'" class="ml-auto bg-red-600 text-white text-[10px] px-1.5 py-0.5 rounded-full font-bold">1</span>
        </a>
        <a href="#" class="flex items-center gap-3 px-4 py-3 text-slate-600 hover:bg-slate-200 rounded-lg transition-transform hover:translate-x-1">
          <ListTodo class="w-5 h-5" />
          <span class="text-sm">Prerequisites</span>
        </a>
      </nav>

      <!-- Draft Summary Widget (Only on Search Screen) -->
      <div v-if="currentScreen === 'search'" class="p-4 bg-[#000666] text-white rounded-xl shadow-lg mb-4">
        <div class="flex justify-between items-center mb-2">
          <span class="text-xs font-semibold opacity-80 uppercase">In Draft</span>
          <span class="bg-[#ffdf9e] text-[#261a00] px-2 py-0.5 rounded text-[10px] font-bold">{{ draftCourses.length }} COURSES</span>
        </div>
        <div class="space-y-2 mb-4">
          <div v-for="course in draftCourses" :key="course.id" class="text-[11px] flex justify-between">
            <span>{{ course.id }} {{ course.name }}</span>
            <span class="opacity-70">{{ course.credits.toFixed(1) }}</span>
          </div>
        </div>
        <button @click="setScreen('registration')" class="w-full py-2.5 bg-[#51b2fe] text-[#001d32] font-bold text-xs rounded-lg active:scale-95 transition-all">
          Submit Registration
        </button>
      </div>

      <div class="pt-4 border-t border-slate-200 mt-auto">
        <div class="flex justify-between px-2">
          <button class="text-slate-500 flex items-center gap-1 text-sm hover:text-[#000666] transition-colors">
            <Settings class="w-4 h-4" />
            Settings
          </button>
          <button class="text-slate-500 flex items-center gap-1 text-sm hover:text-[#000666] transition-colors">
            <HelpCircle class="w-4 h-4" />
            Support
          </button>
        </div>
      </div>
    </aside>

    <!-- Main Content -->
    <main class="lg:ml-72 pt-16 min-h-screen">
      
      <!-- Screen: Course Discovery -->
      <div v-if="currentScreen === 'search'" class="max-w-6xl mx-auto p-6 md:p-10">
        <header class="mb-12">
          <h1 class="text-5xl md:text-6xl font-headline font-bold text-[#000666] tracking-tight mb-4">Course Discovery</h1>
          <p class="text-slate-600 text-lg max-w-2xl leading-relaxed">
            Explore and architect your upcoming semester. Use filters to narrow down your search or browse the curated list below.
          </p>
        </header>

        <section class="mb-10 flex flex-col md:flex-row gap-4">
          <div class="flex-1 relative group">
            <Search class="absolute left-4 top-1/2 -translate-y-1/2 text-slate-400 group-focus-within:text-[#000666] transition-colors w-5 h-5" />
            <input type="text" placeholder="Search by course code, title, or professor..." class="w-full pl-12 pr-4 py-4 bg-slate-100 border-none rounded-xl text-[#191c1d] focus:ring-2 focus:ring-[#000666] transition-all placeholder:text-slate-400" />
          </div>
          <button class="px-6 py-4 bg-slate-200 rounded-xl flex items-center justify-center gap-2 font-semibold hover:bg-slate-300 transition-colors">
            <ListTodo class="w-5 h-5" />
            <span>Advanced Filters</span>
          </button>
        </section>

        <div class="grid grid-cols-1 xl:grid-cols-12 gap-8">
          <!-- Filters Column -->
          <aside class="xl:col-span-3 space-y-8">
            <div>
              <h3 class="font-headline font-semibold text-sm mb-4 uppercase tracking-wider text-slate-500">Department</h3>
              <div class="flex flex-wrap gap-2">
                <button class="px-4 py-2 bg-[#000666] text-white rounded-full text-xs font-semibold">ALL</button>
                <button class="px-4 py-2 bg-slate-200 hover:bg-slate-300 rounded-full text-xs font-semibold transition-colors">CS</button>
                <button class="px-4 py-2 bg-slate-200 hover:bg-slate-300 rounded-full text-xs font-semibold transition-colors">MATH</button>
                <button class="px-4 py-2 bg-slate-200 hover:bg-slate-300 rounded-full text-xs font-semibold transition-colors">HIST</button>
                <button class="px-4 py-2 bg-slate-200 hover:bg-slate-300 rounded-full text-xs font-semibold transition-colors">ENG</button>
              </div>
            </div>
            <div>
              <h3 class="font-headline font-semibold text-sm mb-4 uppercase tracking-wider text-slate-500">Course Level</h3>
              <div class="space-y-2">
                <label v-for="level in ['100 - Introductory', '200 - Intermediate', '300 - Advanced', '400 - Graduate/Senior']" :key="level" class="flex items-center gap-3 cursor-pointer group">
                  <input type="checkbox" :checked="level === '300 - Advanced'" class="rounded text-[#000666] focus:ring-[#000666] h-5 w-5 border-slate-300" />
                  <span class="text-sm font-medium group-hover:text-[#000666]">{{ level }}</span>
                </label>
              </div>
            </div>
            <div>
              <h3 class="font-headline font-semibold text-sm mb-4 uppercase tracking-wider text-slate-500">Credit Hours</h3>
              <input type="range" min="1" max="5" value="3" class="w-full h-1.5 bg-slate-200 rounded-lg appearance-none cursor-pointer accent-[#000666]" />
              <div class="flex justify-between text-[10px] mt-2 font-bold text-slate-500">
                <span>1 CR</span>
                <span>3 CR</span>
                <span>5 CR</span>
              </div>
            </div>
            <div>
              <h3 class="font-headline font-semibold text-sm mb-4 uppercase tracking-wider text-slate-500">Preferred Days</h3>
              <div class="grid grid-cols-5 gap-1">
                <button v-for="day in ['M', 'T', 'W', 'R', 'F']" :key="day" :class="{'bg-[#000666] text-white': day === 'T' || day === 'R', 'bg-slate-200': day !== 'T' && day !== 'R'}" class="h-10 flex items-center justify-center rounded text-xs font-bold hover:bg-[#000666] hover:text-white transition-colors">
                  {{ day }}
                </button>
              </div>
            </div>
          </aside>

          <!-- Course Grid -->
          <div class="xl:col-span-9 space-y-6">
            <div v-for="course in courses" :key="course.id" class="bg-white rounded-2xl p-6 shadow-sm flex flex-col md:flex-row md:items-center relative overflow-hidden group hover:shadow-md transition-shadow">
              <div class="absolute left-0 top-0 bottom-0 w-[4px]" :style="{ backgroundColor: course.color }"></div>
              <div class="flex-1">
                <div class="flex items-center gap-3 mb-2">
                  <span class="bg-slate-100 text-[#000666] px-2.5 py-1 rounded text-[11px] font-bold tracking-tight">{{ course.code }}</span>
                  <span :style="{ color: course.color }" class="font-bold text-[10px] uppercase tracking-widest flex items-center">
                    <span class="w-1.5 h-1.5 rounded-full mr-2" :style="{ backgroundColor: course.color }"></span> {{ course.status }}
                  </span>
                </div>
                <h3 class="text-2xl font-headline font-semibold text-indigo-950 mb-2">{{ course.name }}</h3>
                <div class="flex flex-wrap gap-6 text-sm text-slate-500">
                  <div class="flex items-center gap-2">
                    <User class="w-4 h-4" />
                    <span>{{ course.professor }}</span>
                  </div>
                  <div class="flex items-center gap-2">
                    <Calendar class="w-4 h-4" />
                    <span>{{ course.schedule }}</span>
                  </div>
                  <div class="flex items-center gap-2">
                    <GraduationCap class="w-4 h-4" />
                    <span>{{ course.credits.toFixed(1) }} Credits</span>
                  </div>
                </div>
              </div>
              <div class="mt-6 md:mt-0 flex items-center gap-3">
                <button @click="openCourse(course)" class="px-5 py-2.5 bg-slate-100 text-slate-800 font-semibold text-sm rounded-lg hover:bg-slate-200 transition-colors">
                  Expand Sections
                </button>
                <button class="w-11 h-11 bg-slate-200 text-[#000666] rounded-lg flex items-center justify-center hover:scale-105 active:scale-95 transition-all">
                  <CheckCircle v-if="course.id === 'MATH-210'" class="w-6 h-6" />
                  <span v-else class="text-2xl font-bold">+</span>
                </button>
              </div>
            </div>
            
            <!-- Pagination -->
            <div class="pt-8 flex justify-center gap-2">
              <button class="w-10 h-10 flex items-center justify-center bg-slate-200 rounded-lg text-slate-800 font-bold">1</button>
              <button class="w-10 h-10 flex items-center justify-center hover:bg-slate-200 rounded-lg text-slate-500">2</button>
              <button class="w-10 h-10 flex items-center justify-center hover:bg-slate-200 rounded-lg text-slate-500">3</button>
              <button class="w-10 h-10 flex items-center justify-center hover:bg-slate-200 rounded-lg text-slate-500">
                <ChevronRight class="w-5 h-5" />
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- Screen: Weekly Overview -->
      <div v-if="currentScreen === 'schedule'" class="flex flex-col h-[calc(100vh-64px)] overflow-hidden bg-slate-50">
        <header class="flex items-center justify-between px-8 py-6">
          <div>
            <h1 class="font-headline text-3xl font-bold tracking-tight text-slate-900">Weekly Overview</h1>
            <p class="text-slate-500 flex items-center gap-2 text-sm">
              <Calendar class="w-4 h-4" />
              Aug 26 - Dec 14, 2024
            </p>
          </div>
          <div class="flex items-center gap-3">
            <button @click="setScreen('search')" class="flex items-center gap-2 px-4 py-2 rounded-full bg-slate-200 text-slate-600 font-semibold text-sm hover:bg-slate-300 transition-colors">
              <ArrowLeft class="w-4 h-4" />
              Back to Search
            </button>
            <button @click="setScreen('registration')" class="flex items-center gap-2 px-5 py-2 rounded-full bg-[#000666] text-white font-headline font-bold text-sm shadow-md hover:shadow-lg transition-all">
              <CloudDone class="w-4 h-4" />
              Finalize Draft
            </button>
          </div>
        </header>

        <div class="flex-1 px-8 pb-8 overflow-hidden flex gap-8">
          <!-- Calendar Grid -->
          <div class="flex-1 bg-white rounded-2xl shadow-sm border border-slate-200 flex flex-col overflow-hidden">
            <div class="grid grid-cols-[80px_1fr_1fr_1fr_1fr_1fr] border-b border-slate-100 bg-slate-50/50">
              <div class="h-12"></div>
              <div v-for="day in ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday']" :key="day" class="h-12 flex items-center justify-center font-headline font-bold text-[10px] uppercase tracking-widest text-slate-500">{{ day }}</div>
            </div>
            <div class="flex-1 overflow-y-auto relative">
              <div class="grid grid-cols-[80px_1fr_1fr_1fr_1fr_1fr] grid-rows-[repeat(11,minmax(80px,1fr))] h-full">
                <div v-for="hour in ['08:00 AM', '09:00 AM', '10:00 AM', '11:00 AM', '12:00 PM', '01:00 PM', '02:00 PM', '03:00 PM', '04:00 PM', '05:00 PM', '06:00 PM']" :key="hour" class="flex justify-center pt-2 text-[10px] font-bold text-slate-400 uppercase tracking-tighter">{{ hour }}</div>
                
                <!-- Grid Background -->
                <div v-for="i in 5" :key="i" :class="i % 2 === 0 ? 'bg-slate-50/30' : 'bg-white'" class="row-span-full"></div>

                <!-- Course Blocks -->
                <!-- CS 301 -->
                <div class="col-start-2 row-start-2 row-span-2 m-1 p-3 rounded-xl bg-[#1a237e] text-white shadow-sm border-l-[3px] border-[#51b2fe]">
                  <span class="block font-headline font-bold text-xs mb-1">CS 301</span>
                  <span class="block text-[10px] font-medium opacity-80 uppercase">Algorithms</span>
                  <div class="mt-2 flex items-center gap-1">
                    <MapPin class="w-3 h-3" />
                    <span class="text-[9px]">Gates 402</span>
                  </div>
                </div>
                <div class="col-start-4 row-start-2 row-span-2 m-1 p-3 rounded-xl bg-[#1a237e] text-white shadow-sm border-l-[3px] border-[#51b2fe]">
                  <span class="block font-headline font-bold text-xs mb-1">CS 301</span>
                  <span class="block text-[10px] font-medium opacity-80 uppercase">Algorithms</span>
                </div>

                <!-- MATH 215 -->
                <div class="col-start-3 row-start-4 row-span-2 m-1 p-3 rounded-xl bg-[#1a237e] text-white shadow-sm border-l-[3px] border-[#51b2fe]">
                  <span class="block font-headline font-bold text-xs mb-1">MATH 215</span>
                  <span class="block text-[10px] font-medium opacity-80 uppercase">Linear Algebra</span>
                </div>
                <div class="col-start-5 row-start-4 row-span-2 m-1 p-3 rounded-xl bg-[#1a237e] text-white shadow-sm border-l-[3px] border-[#51b2fe]">
                  <span class="block font-headline font-bold text-xs mb-1">MATH 215</span>
                  <span class="block text-[10px] font-medium opacity-80 uppercase">Linear Algebra</span>
                </div>

                <!-- CONFLICT: PHYS 101 -->
                <div class="col-start-3 row-start-5 row-span-3 m-1 p-3 rounded-xl bg-red-50 text-red-900 ring-2 ring-red-500 shadow-lg z-10">
                  <div class="flex items-start justify-between">
                    <div>
                      <span class="block font-headline font-bold text-xs mb-1">PHYS 101</span>
                      <span class="block text-[10px] font-medium opacity-80 uppercase">Intro Physics</span>
                    </div>
                    <AlertTriangle class="w-5 h-5 text-red-600" />
                  </div>
                  <div class="mt-2 bg-red-100 rounded-lg p-1.5 flex items-center gap-2">
                    <span class="text-[9px] font-bold text-red-600 uppercase">Time Conflict</span>
                  </div>
                </div>

                <!-- ART 110 -->
                <div class="col-start-6 row-start-6 row-span-4 m-1 p-3 rounded-xl bg-[#1a237e] text-white shadow-sm border-l-[3px] border-[#51b2fe]">
                  <span class="block font-headline font-bold text-xs mb-1">ART 110</span>
                  <span class="block text-[10px] font-medium opacity-80 uppercase">Digital Design</span>
                  <span class="block text-[9px] mt-4 opacity-70 italic leading-tight">Studio Session B</span>
                </div>
              </div>
            </div>
          </div>

          <!-- Pending Placement Panel -->
          <aside class="hidden xl:flex flex-col w-80 space-y-6">
            <div>
              <h3 class="font-headline font-bold text-sm text-indigo-950 flex items-center gap-2">
                <ShoppingCart class="w-5 h-5" />
                Pending Placement
              </h3>
              <p class="text-xs text-slate-500 mt-1">Courses without fixed times or online sections.</p>
            </div>
            <div class="space-y-4">
              <div v-for="course in [{id: 'SOC 205', name: 'Sociology of Tech', credits: 3, type: 'Async Online'}, {id: 'ENG 410', name: 'Post-Modern Fiction', credits: 4, type: 'TBA - Pending Room'}]" :key="course.id" class="p-4 bg-white rounded-xl shadow-sm border-l-[3px] border-[#fabd00] hover:translate-y-[-2px] transition-transform">
                <div class="flex justify-between items-start mb-2">
                  <span class="font-headline font-bold text-xs text-slate-900">{{ course.id }}</span>
                  <span class="text-[10px] font-bold px-1.5 py-0.5 bg-slate-100 rounded text-slate-500">{{ course.credits }} Cr.</span>
                </div>
                <p class="text-[11px] font-medium text-slate-600 uppercase mb-3">{{ course.name }}</p>
                <div class="flex items-center gap-2 mb-4">
                  <span v-if="course.type === 'Async Online'" class="w-1.5 h-1.5 rounded-full bg-[#fabd00]"></span>
                  <Calendar v-else class="w-3 h-3 text-slate-400" />
                  <span class="text-[10px] text-slate-500 font-semibold">{{ course.type }}</span>
                </div>
                <button class="w-full py-2 bg-slate-100 text-indigo-700 font-label text-[10px] font-bold uppercase tracking-widest rounded-lg hover:bg-[#000666] hover:text-white transition-colors">
                  Add to Grid
                </button>
              </div>
            </div>
            <div class="mt-auto bg-[#1a237e] p-4 rounded-2xl text-white relative overflow-hidden">
              <div class="relative z-10">
                <h4 class="font-headline font-bold text-xs mb-1">Registration Ready?</h4>
                <p class="text-[10px] opacity-70 mb-4">Your draft is 80% complete. Resolve conflicts to proceed.</p>
                <div class="flex items-center gap-2 text-xs font-bold">
                  <CheckCircle class="w-4 h-4" />
                  12 / 15 Credits
                </div>
              </div>
              <div class="absolute -right-4 -bottom-4 w-24 h-24 bg-[#000666] rounded-full opacity-20 blur-2xl"></div>
            </div>
          </aside>
        </div>
      </div>

      <!-- Screen: Registration Dashboard -->
      <div v-if="currentScreen === 'registration'" class="max-w-7xl mx-auto p-6 md:p-12">
        <header class="mb-12">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-6">
            <div>
              <span class="text-[#000666] font-label text-sm font-semibold tracking-widest uppercase mb-2 block">Registration Dashboard</span>
              <h1 class="text-5xl font-headline font-bold text-slate-900 tracking-tight">Fall Semester 2024</h1>
              <p class="text-slate-500 mt-3 text-lg max-w-2xl">Review your final course selection and confirm your enrollment for the upcoming academic period.</p>
            </div>
            <div class="bg-slate-100 px-8 py-6 rounded-xl border-l-4 border-[#fabd00]">
              <p class="text-slate-500 font-label text-xs uppercase tracking-tighter mb-1">Current Load</p>
              <p class="text-3xl font-headline font-bold text-[#000666]">15 Credits Total</p>
            </div>
          </div>
        </header>

        <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
          <section class="lg:col-span-2 space-y-6">
            <div class="bg-white rounded-xl p-8 shadow-sm">
              <div class="flex items-center justify-between mb-8">
                <h3 class="text-xl font-headline font-semibold text-slate-900">Registration Summary</h3>
                <span class="text-xs font-label text-slate-500">5 SECTIONS SELECTED</span>
              </div>
              <div class="space-y-4">
                <div v-for="(course, i) in [
                  {name: 'Advanced Architectural Theory', code: 'ARCH-402', section: '01', credits: 3.0, status: 'In Progress', color: '#00639a'},
                  {name: 'Urban Planning Dynamics', code: 'PLN-315', section: '04', credits: 4.0, status: 'Enrolled', color: '#fabd00'},
                  {name: 'Sustainable Materials Lab', code: 'ENV-210', section: '02', credits: 4.0, status: 'In Progress', color: '#00639a'},
                  {name: 'Structures II', code: 'ENG-305', section: '01', credits: 3.0, status: 'In Progress', color: '#00639a'},
                  {name: 'Architectural Elective', code: 'ELEC-100', section: '01', credits: 1.0, status: 'In Progress', color: '#d1d5db'}
                ]" :key="course.code" class="flex items-center justify-between p-5 bg-slate-50 rounded-lg hover:bg-slate-100 transition-colors">
                  <div class="flex gap-5 items-center">
                    <div class="w-1 h-12 rounded-full" :style="{ backgroundColor: course.color }"></div>
                    <div>
                      <h4 class="font-headline font-semibold text-slate-900">{{ course.name }}</h4>
                      <p class="text-slate-500 text-sm">{{ course.code }} • Section {{ course.section }}</p>
                    </div>
                  </div>
                  <div class="text-right flex items-center gap-8">
                    <div class="hidden sm:block">
                      <p class="text-xs font-label text-slate-500 uppercase">Credits</p>
                      <p class="font-semibold text-[#000666]">{{ course.credits.toFixed(1) }}</p>
                    </div>
                    <div :class="course.status === 'Enrolled' ? 'bg-slate-200' : 'bg-[#cee5ff]'" class="px-3 py-1 rounded-full">
                      <span class="text-[10px] font-bold uppercase tracking-wider" :class="course.status === 'Enrolled' ? 'text-slate-600' : 'text-[#004a75]'">{{ course.status }}</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="flex flex-col sm:flex-row gap-4 items-center justify-between p-8 bg-[#1a237e] rounded-xl text-white">
              <div class="flex items-center gap-4">
                <div class="p-3 bg-white/10 rounded-full">
                  <Verified class="w-6 h-6 text-white" />
                </div>
                <div>
                  <p class="font-headline font-semibold">Finalize Enrollment</p>
                  <p class="text-sm opacity-80">All course requirements and prerequisites verified.</p>
                </div>
              </div>
              <button class="w-full sm:w-auto px-10 py-4 bg-white text-[#000666] font-headline font-bold rounded-xl hover:scale-[1.02] active:scale-95 transition-all shadow-lg">
                Confirm Registration
              </button>
            </div>
          </section>

          <aside class="space-y-8">
            <div class="bg-white rounded-xl p-6 shadow-sm">
              <div class="flex items-center justify-between mb-4">
                <h3 class="font-headline font-semibold text-slate-900">Weekly Preview</h3>
                <ArrowLeft class="w-4 h-4 text-slate-400 rotate-135" />
              </div>
              <div class="grid grid-cols-5 gap-1 h-48">
                <div v-for="i in 5" :key="i" class="bg-slate-50 rounded-sm relative">
                  <div v-if="i === 1 || i === 3 || i === 5" class="absolute top-4 left-0 right-0 h-8 bg-[#00639a]/20 border-l-2 border-[#00639a] rounded-r-sm"></div>
                  <div v-if="i === 2 || i === 4" class="absolute top-12 left-0 right-0 h-12 bg-[#fabd00]/20 border-l-2 border-[#fabd00] rounded-r-sm"></div>
                  <div v-if="i === 2 || i === 4" class="absolute bottom-8 left-0 right-0 h-8 bg-[#00639a]/20 border-l-2 border-[#00639a] rounded-r-sm"></div>
                </div>
              </div>
              <div class="mt-4 flex justify-between text-[10px] font-label text-slate-500 uppercase tracking-widest">
                <span>Mon</span><span>Tue</span><span>Wed</span><span>Thu</span><span>Fri</span>
              </div>
            </div>

            <div class="bg-slate-100 rounded-xl p-6">
              <h3 class="font-headline font-semibold text-slate-900 mb-4">Academic Notice</h3>
              <ul class="space-y-4">
                <li class="flex gap-3 items-start">
                  <Info class="w-5 h-5 text-[#00639a]" />
                  <p class="text-xs text-slate-500 leading-relaxed">Changes to your registration can be made without penalty until **September 15th, 2024**.</p>
                </li>
                <li class="flex gap-3 items-start">
                  <GraduationCap class="w-5 h-5 text-[#00639a]" />
                  <p class="text-xs text-slate-500 leading-relaxed">A full-time load of at least 12 credits is required to maintain your scholarship status.</p>
                </li>
              </ul>
            </div>

            <div class="h-48 rounded-xl overflow-hidden relative group">
              <img src="https://picsum.photos/seed/campus/400/300" alt="Campus" class="w-full h-full object-cover grayscale opacity-40 group-hover:grayscale-0 transition-all duration-700" />
              <div class="absolute inset-0 bg-gradient-to-t from-[#000666]/80 to-transparent flex items-end p-6">
                <p class="text-white font-headline font-bold text-lg leading-tight">Architecture & Urban Planning Department</p>
              </div>
            </div>
          </aside>
        </div>
      </div>
    </main>

    <!-- Bottom Navigation Bar (Mobile) -->
    <nav class="fixed bottom-0 left-0 w-full flex justify-around items-center px-4 py-3 bg-white/90 backdrop-blur-lg border-t border-slate-200 md:hidden z-50 rounded-t-2xl shadow-lg">
      <button @click="setScreen('search')" :class="currentScreen === 'search' ? 'text-[#000666] bg-slate-100' : 'text-slate-400'" class="flex flex-col items-center justify-center rounded-xl px-4 py-1 transition-colors">
        <Search class="w-6 h-6" />
        <span class="text-[10px] uppercase font-bold mt-1">Search</span>
      </button>
      <button @click="setScreen('schedule')" :class="currentScreen === 'schedule' ? 'text-[#000666] bg-slate-100' : 'text-slate-400'" class="flex flex-col items-center justify-center rounded-xl px-4 py-1 transition-colors">
        <Calendar class="w-6 h-6" />
        <span class="text-[10px] uppercase font-bold mt-1">Schedule</span>
      </button>
      <button @click="setScreen('registration')" :class="currentScreen === 'registration' ? 'text-[#000666] bg-slate-100' : 'text-slate-400'" class="flex flex-col items-center justify-center rounded-xl px-4 py-1 transition-colors">
        <ShoppingCart class="w-6 h-6" />
        <span class="text-[10px] uppercase font-bold mt-1">Cart</span>
      </button>
      <button class="flex flex-col items-center justify-center text-slate-400 rounded-xl px-4 py-1">
        <User class="w-6 h-6" />
        <span class="text-[10px] uppercase font-bold mt-1">Profile</span>
      </button>
    </nav>

    <!-- Course Detail Slide-over -->
    <div v-if="showCourseDetail" class="fixed inset-0 z-[100] flex items-center justify-center p-4 sm:p-6">
      <div @click="closeCourse" class="absolute inset-0 bg-slate-900/40 backdrop-blur-sm"></div>
      <div class="relative w-full max-w-5xl bg-white shadow-2xl rounded-2xl overflow-hidden flex flex-col max-h-[90vh]">
        <header class="p-8 md:p-12 bg-white/60 backdrop-blur-md sticky top-0 z-10 border-b border-slate-100">
          <div class="flex justify-between items-start mb-4">
            <span class="bg-[#1a237e] text-[#8690ee] px-3 py-1 rounded-full text-xs font-bold tracking-widest uppercase">UNDERGRADUATE</span>
            <button @click="closeCourse" class="text-slate-400 hover:bg-slate-100 p-2 rounded-full transition-colors">
              <X class="w-6 h-6" />
            </button>
          </div>
          <h1 class="text-4xl md:text-5xl font-headline font-bold text-[#000666] tracking-tight leading-tight">
            {{ selectedCourse?.code }}: {{ selectedCourse?.name }}
          </h1>
          <div class="flex flex-wrap gap-4 mt-6 text-slate-500 font-semibold text-sm uppercase">
            <span class="flex items-center gap-1"><GraduationCap class="w-4 h-4" /> {{ selectedCourse?.credits.toFixed(1) }} Credits</span>
            <span class="flex items-center gap-1"><Calendar class="w-4 h-4" /> Fall 2024</span>
            <span class="flex items-center gap-1"><ListTodo class="w-4 h-4" /> Core Requirement</span>
          </div>
        </header>

        <div class="flex-1 overflow-y-auto px-8 md:px-12 pb-12 space-y-12 py-8">
          <section class="grid grid-cols-1 md:grid-cols-3 gap-12">
            <div class="md:col-span-2 space-y-4">
              <h3 class="text-slate-900 font-headline font-semibold text-xl">Course Description</h3>
              <p class="text-slate-600 leading-relaxed">
                An introduction to the fundamental concepts of computer science and algorithmic problem solving. Topics include data types, control structures, functions, arrays, and the mechanics of execution, testing, and debugging. This course emphasizes the development of logical thinking and structured programming techniques.
              </p>
            </div>
            <div class="bg-slate-50 p-6 rounded-2xl space-y-4">
              <h3 class="text-[#000666] font-headline font-semibold text-lg">Prerequisites</h3>
              <ul class="space-y-3">
                <li class="flex items-start gap-3 text-sm text-slate-600 font-medium">
                  <CheckCircle class="w-5 h-5 text-[#00639a] fill-[#00639a] text-white" />
                  MATH-095 or equivalent placement
                </li>
                <li class="flex items-start gap-3 text-sm text-slate-600 font-medium">
                  <Info class="w-5 h-5 text-slate-400" />
                  Recommended: Digital Literacy 101
                </li>
              </ul>
            </div>
          </section>

          <section class="space-y-6">
            <div class="flex items-end justify-between">
              <h3 class="text-slate-900 font-headline font-semibold text-2xl">Available Sections</h3>
              <p class="text-slate-500 text-sm font-bold uppercase tracking-widest">3 Sections Found</p>
            </div>
            
            <div class="space-y-4">
              <div v-for="section in sections" :key="section.id" class="bg-slate-50 p-6 rounded-2xl border-l-4 flex flex-col md:flex-row md:items-center justify-between gap-6" :style="{ borderColor: section.color }">
                <div class="flex items-center gap-4">
                  <div class="h-10 w-10 rounded-full flex items-center justify-center font-bold font-headline" :style="{ backgroundColor: section.color + '20', color: section.color }">
                    {{ section.id }}
                  </div>
                  <div>
                    <div class="font-headline font-semibold text-slate-900">{{ section.professor }}</div>
                    <div class="text-xs text-slate-500">{{ section.role }}</div>
                  </div>
                </div>
                
                <div>
                  <div class="text-slate-900 font-semibold text-sm">{{ section.days }}</div>
                  <div class="text-xs text-slate-500">{{ section.time }}</div>
                </div>

                <div class="flex items-center gap-1 text-slate-900 font-medium text-sm">
                  <MapPin class="w-4 h-4 text-slate-400" />
                  {{ section.location }}
                </div>

                <div>
                  <div class="flex items-center gap-2">
                    <div class="w-24 h-2 bg-slate-200 rounded-full overflow-hidden">
                      <div class="h-full" :style="{ width: section.progress + '%', backgroundColor: section.color }"></div>
                    </div>
                    <span class="text-sm font-bold" :style="{ color: section.color }">{{ section.capacity }}</span>
                  </div>
                  <div class="text-[10px] uppercase tracking-tighter font-bold mt-1" :style="{ color: section.color }">{{ section.status }}</div>
                </div>

                <button :class="section.status === 'Waitlist Only' ? 'bg-slate-200 text-slate-600' : 'bg-[#000666] text-white'" class="px-6 py-2.5 rounded-full font-semibold text-sm hover:shadow-lg active:scale-95 transition-all">
                  {{ section.status === 'Waitlist Only' ? 'Join Waitlist' : 'Add to Draft' }}
                </button>
              </div>
            </div>
          </section>
        </div>
      </div>
    </div>
  </div>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Manrope:wght@600;700;800&family=Inter:wght@400;500;600&display=swap');

:root {
  --font-headline: 'Manrope', sans-serif;
  --font-body: 'Inter', sans-serif;
}

.font-headline { font-family: var(--font-headline); }
.font-body { font-family: var(--font-body); }

.rotate-135 { transform: rotate(135deg); }
</style>
