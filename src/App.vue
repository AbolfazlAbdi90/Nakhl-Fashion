<script setup lang="ts">
import { computed, onMounted, ref, watch } from 'vue'
import {
  Search,
  ShoppingBag,
  Sun,
  Moon,
  Menu,
  X,
  ArrowLeft,
  Heart,
  Truck,
  ShieldCheck,
  Headphones,
  Instagram,
  Send,
  Plus,
  Minus,
  Trash2,
  Check,
  Star,
  Phone,
  MapPin,
  Mail,
  Sparkles,
  SlidersHorizontal,
  HeartOff,
} from 'lucide-vue-next'

interface Product {
  id: number
  name: string
  category: string
  categoryLabel: string
  price: number
  oldPrice?: number
  stock: number
  image: string
  badge?: string
  description: string
}

interface CartItem {
  productId: number
  quantity: number
}

const products = ref<Product[]>([
  {
    id: 1,
    name: 'مانتو کتی لینن آریا',
    category: 'manto',
    categoryLabel: 'مانتو',
    price: 1250000,
    oldPrice: 1490000,
    stock: 5,
    image:
      'https://images.unsplash.com/photo-1591047139829-d91aecb6caea?auto=format&fit=crop&w=900&q=85',
    badge: 'پرفروش',
    description: 'مانتو کتی با پارچه لینن و برش آزاد',
  },
  {
    id: 2,
    name: 'شومیز کلاسیک مایا',
    category: 'shirt',
    categoryLabel: 'شومیز',
    price: 680000,
    stock: 8,
    image:
      'https://images.unsplash.com/photo-1551163943-3f6a855d1153?auto=format&fit=crop&w=900&q=85',
    description: 'شومیز مینیمال مناسب استایل روزمره',
  },
  {
    id: 3,
    name: 'شلوار پارچه‌ای لینن',
    category: 'pants',
    categoryLabel: 'شلوار',
    price: 790000,
    oldPrice: 920000,
    stock: 4,
    image:
      'https://images.unsplash.com/photo-1509631179647-0177331693ae?auto=format&fit=crop&w=900&q=85',
    badge: 'تخفیف ویژه',
    description: 'شلوار پارچه‌ای با تن‌خور راحت',
  },
  {
    id: 4,
    name: 'پالتو زمستانی آوین',
    category: 'manto',
    categoryLabel: 'مانتو',
    price: 2180000,
    stock: 3,
    image:
      'https://images.unsplash.com/photo-1548624149-f2b7c8e4a6d6?auto=format&fit=crop&w=900&q=85',
    description: 'پالتوی خوش‌فرم با طراحی کلاسیک',
  },
  {
    id: 5,
    name: 'شومیز سفید الگانس',
    category: 'shirt',
    categoryLabel: 'شومیز',
    price: 720000,
    stock: 6,
    image:
      'https://images.unsplash.com/photo-1598554747436-c9293d6a588f?auto=format&fit=crop&w=900&q=85',
    description: 'شومیز سفید با طراحی ظریف',
  },
  {
    id: 6,
    name: 'شلوار جین کلاسیک',
    category: 'pants',
    categoryLabel: 'شلوار',
    price: 950000,
    stock: 7,
    image:
      'https://images.unsplash.com/photo-1541099649105-f69ad21f3246?auto=format&fit=crop&w=900&q=85',
    description: 'جین خوش‌دوخت با فرم استاندارد',
  },
  {
    id: 7,
    name: 'مانتو کژوال دایانا',
    category: 'manto',
    categoryLabel: 'مانتو',
    price: 1380000,
    stock: 4,
    image:
      'https://images.unsplash.com/photo-1483985988355-763728e1935b?auto=format&fit=crop&w=900&q=85',
    description: 'مانتوی سبک برای استایل روزانه',
  },
  {
    id: 8,
    name: 'بلوز بافت نچرال',
    category: 'shirt',
    categoryLabel: 'شومیز',
    price: 890000,
    stock: 0,
    image:
      'https://images.unsplash.com/photo-1434389677669-e08b4cac3105?auto=format&fit=crop&w=900&q=85',
    description: 'بلوز بافت نرم و لطیف',
  },
])

const categories = [
  { id: 'all', title: 'همه محصولات', count: '۰۸' },
  { id: 'manto', title: 'مانتو و پالتو', count: '۰۳' },
  { id: 'shirt', title: 'شومیز و بلوز', count: '۰۳' },
  { id: 'pants', title: 'شلوار و دامن', count: '۰۲' },
]

const testimonials = [
  {
    name: 'نگار محمدی',
    text: 'کیفیت لباس‌ها واقعاً عالی بود. بسته‌بندی هم خیلی شیک و با سلیقه انجام شده بود.',
    role: 'مشتری نخل',
  },
  {
    name: 'سارا احمدی',
    text: 'مدل لباس دقیقاً همون چیزی بود که توی عکس دیده بودم. قطعاً دوباره خرید می‌کنم.',
    role: 'مشتری نخل',
  },
  {
    name: 'مهسا رضایی',
    text: 'از راهنمایی و برخورد خوب تیم نخل خیلی راضی بودم. تجربه خرید خوبی داشتم.',
    role: 'مشتری نخل',
  },
]

const activeCategory = ref('all')
const searchQuery = ref('')
const cart = ref<CartItem[]>([])
const favorites = ref<number[]>([])
const isDark = ref(false)
const isCartOpen = ref(false)
const isFavoritesOpen = ref(false)
const isMobileMenuOpen = ref(false)
const toastMessage = ref('')
const toastVisible = ref(false)
const currentTestimonial = ref(0)

const contactForm = ref({
  name: '',
  phone: '',
  subject: '',
  message: '',
})

const newsletterEmail = ref('')

const filteredProducts = computed(() => {
  return products.value.filter((product) => {
    const categoryMatch =
      activeCategory.value === 'all' || product.category === activeCategory.value

    const searchMatch = product.name.toLowerCase().includes(searchQuery.value.trim().toLowerCase())

    return categoryMatch && searchMatch
  })
})

const favoriteProducts = computed(() =>
  products.value.filter((product) => favorites.value.includes(product.id)),
)

const cartItems = computed(() =>
  cart.value
    .map((item) => {
      const product = products.value.find((p) => p.id === item.productId)
      return product ? { ...product, quantity: item.quantity } : null
    })
    .filter((item) => item !== null),
)

const cartCount = computed(() => cart.value.reduce((total, item) => total + item.quantity, 0))

const cartTotal = computed(() =>
  cartItems.value.reduce((total, item) => total + item.price * item.quantity, 0),
)

const formatPrice = (price: number) => price.toLocaleString('fa-IR') + ' تومان'

function showToast(message: string) {
  toastMessage.value = message
  toastVisible.value = true

  window.setTimeout(() => {
    toastVisible.value = false
  }, 2500)
}

// Category navigation
function selectCategory(categoryId: string) {
  activeCategory.value = categoryId
  searchQuery.value = ''

  document.getElementById('products')?.scrollIntoView({
    behavior: 'smooth',
    block: 'start',
  })
}

// Favorites
function toggleFavorite(product: Product) {
  const index = favorites.value.indexOf(product.id)

  if (index !== -1) {
    favorites.value.splice(index, 1)
    showToast('از علاقه‌مندی‌ها حذف شد.')
  } else {
    favorites.value.push(product.id)
    showToast('به علاقه‌مندی‌ها اضافه شد.')
  }

  localStorage.setItem('nakhl-favorites', JSON.stringify(favorites.value))
}

function isFavorite(productId: number) {
  return favorites.value.includes(productId)
}

// Cart
function saveCart() {
  localStorage.setItem('nakhl-cart', JSON.stringify(cart.value))
}

function addToCart(product: Product) {
  if (product.stock <= 0) return

  const item = cart.value.find((i) => i.productId === product.id)

  if (item) {
    item.quantity++
  } else {
    cart.value.push({
      productId: product.id,
      quantity: 1,
    })
  }

  product.stock--
  saveCart()
  showToast('محصول به سبد خرید اضافه شد.')
}

function changeQuantity(productId: number, amount: number) {
  const item = cart.value.find((i) => i.productId === productId)
  const product = products.value.find((p) => p.id === productId)

  if (!item || !product) return

  if (amount > 0) {
    if (product.stock <= 0) {
      showToast('موجودی محصول کافی نیست.')
      return
    }

    item.quantity++
    product.stock--
  } else {
    item.quantity--
    product.stock++

    if (item.quantity <= 0) {
      cart.value = cart.value.filter((i) => i.productId !== productId)
    }
  }

  saveCart()
}

function removeFromCart(productId: number) {
  const item = cart.value.find((i) => i.productId === productId)
  const product = products.value.find((p) => p.id === productId)

  if (item && product) {
    product.stock += item.quantity
  }

  cart.value = cart.value.filter((i) => i.productId !== productId)
  saveCart()
  showToast('محصول از سبد خرید حذف شد.')
}

function checkout() {
  if (!cart.value.length) return

  showToast('سفارش آزمایشی شما ثبت شد.')
  cart.value = []
  saveCart()
  isCartOpen.value = false
}

// Theme
function toggleTheme() {
  isDark.value = !isDark.value
  document.documentElement.classList.toggle('dark', isDark.value)

  localStorage.setItem('nakhl-theme', isDark.value ? 'dark' : 'light')
}

// Contact
function submitContact() {
  if (
    !contactForm.value.name.trim() ||
    !contactForm.value.phone.trim() ||
    !contactForm.value.message.trim()
  ) {
    showToast('لطفاً فیلدهای ضروری را تکمیل کنید.')
    return
  }

  const messages = JSON.parse(localStorage.getItem('nakhl-messages') || '[]')

  messages.push({
    ...contactForm.value,
    createdAt: new Date().toISOString(),
  })

  localStorage.setItem('nakhl-messages', JSON.stringify(messages))

  contactForm.value = {
    name: '',
    phone: '',
    subject: '',
    message: '',
  }

  showToast('پیام شما با موفقیت ذخیره شد.')
}

// Newsletter
function subscribeNewsletter() {
  if (!newsletterEmail.value.trim()) {
    showToast('لطفاً ایمیل خود را وارد کنید.')
    return
  }

  const emails = JSON.parse(localStorage.getItem('nakhl-newsletter') || '[]')

  if (!emails.includes(newsletterEmail.value)) {
    emails.push(newsletterEmail.value)
    localStorage.setItem('nakhl-newsletter', JSON.stringify(emails))
  }

  newsletterEmail.value = ''
  showToast('عضویت شما ثبت شد.')
}

// Testimonials
function nextTestimonial() {
  currentTestimonial.value = (currentTestimonial.value + 1) % testimonials.length
}

function previousTestimonial() {
  currentTestimonial.value =
    (currentTestimonial.value - 1 + testimonials.length) % testimonials.length
}

onMounted(() => {
  const savedTheme = localStorage.getItem('nakhl-theme')
  isDark.value = savedTheme === 'dark'
  document.documentElement.classList.toggle('dark', isDark.value)

  try {
    const savedCart = JSON.parse(localStorage.getItem('nakhl-cart') || '[]')

    if (Array.isArray(savedCart)) {
      cart.value = savedCart.filter(
        (item) =>
          products.value.some((p) => p.id === item.productId) &&
          Number.isInteger(item.quantity) &&
          item.quantity > 0,
      )
    }
  } catch {
    cart.value = []
  }

  try {
    const savedFavorites = JSON.parse(localStorage.getItem('nakhl-favorites') || '[]')

    if (Array.isArray(savedFavorites)) {
      favorites.value = savedFavorites.filter((id) => products.value.some((p) => p.id === id))
    }
  } catch {
    favorites.value = []
  }
})
</script>

<template>
  <div
    dir="rtl"
    class="min-h-screen overflow-x-hidden bg-[#faf7f1] text-[#382a20] transition-colors duration-300 dark:bg-[#1e1915] dark:text-[#f5ede4]"
  >
    <!-- Announcement -->
    <div class="bg-[#493326] px-4 py-2.5 text-center text-xs text-white">
      کالکشن جدید نخل منتشر شد
      <span class="mx-3 text-[#d1ae8b]">✦</span>
      تجربه‌ای متفاوت از زیبایی و سادگی
    </div>

    <!-- Header -->
    <header
      class="sticky top-0 z-40 border-b border-[#e9dfd3] bg-[#faf7f1]/95 backdrop-blur-xl dark:border-[#40352c] dark:bg-[#241e19]/95"
    >
      <div class="mx-auto flex h-[78px] max-w-[1400px] items-center justify-between px-5 lg:px-12">
        <a href="#home" class="flex items-center gap-3">
          <div
            class="flex h-11 w-11 items-center justify-center rounded-2xl bg-[#79543d] text-xl font-bold text-white"
          >
            ن
          </div>
          <div>
            <h2 class="text-xl font-extrabold">بوتیک نخل</h2>
            <span class="text-[9px] tracking-[3px] text-[#9a816d]">NAKHL BOUTIQUE</span>
          </div>
        </a>

        <nav class="hidden items-center gap-8 text-sm text-[#79695d] dark:text-[#c4b5a6] lg:flex">
          <a href="#home" class="transition hover:text-[#987456]">خانه</a>
          <a href="#collection" class="transition hover:text-[#987456]">کالکشن</a>
          <a href="#products" class="transition hover:text-[#987456]">محصولات</a>
          <a href="#about" class="transition hover:text-[#987456]">درباره ما</a>
          <a href="#contact" class="transition hover:text-[#987456]">تماس با ما</a>
        </nav>

        <div class="flex items-center gap-2">
          <!-- Favorites button -->
          <button
            @click="isFavoritesOpen = true"
            class="relative flex h-10 w-10 items-center justify-center rounded-xl border border-[#e5d9cb] transition hover:border-[#79543d] hover:bg-[#79543d] hover:text-white dark:border-[#514337]"
            aria-label="علاقه‌مندی‌ها"
          >
            <Heart :size="18" />
            <span
              v-if="favorites.length"
              class="absolute -right-1 -top-1 flex h-5 min-w-5 items-center justify-center rounded-full bg-[#79543d] px-1 text-[10px] text-white"
            >
              {{ favorites.length.toLocaleString('fa-IR') }}
            </span>
          </button>

          <!-- Cart -->
          <button
            @click="isCartOpen = true"
            class="relative flex h-10 w-10 items-center justify-center rounded-xl border border-[#e5d9cb] transition hover:border-[#79543d] hover:bg-[#79543d] hover:text-white dark:border-[#514337]"
            aria-label="سبد خرید"
          >
            <ShoppingBag :size="18" />
            <span
              class="absolute -right-1 -top-1 flex h-5 min-w-5 items-center justify-center rounded-full bg-[#79543d] px-1 text-[10px] text-white"
            >
              {{ cartCount.toLocaleString('fa-IR') }}
            </span>
          </button>

          <button
            @click="isMobileMenuOpen = !isMobileMenuOpen"
            class="flex h-10 w-10 items-center justify-center rounded-xl border border-[#e5d9cb] lg:hidden dark:border-[#514337]"
            aria-label="منو"
          >
            <Menu v-if="!isMobileMenuOpen" :size="19" />
            <X v-else :size="19" />
          </button>
        </div>
      </div>

      <nav
        v-if="isMobileMenuOpen"
        class="flex flex-col gap-5 border-t border-[#e9dfd3] bg-[#faf7f1] px-7 py-6 text-sm dark:border-[#40352c] dark:bg-[#241e19] lg:hidden"
      >
        <a @click="isMobileMenuOpen = false" href="#home">خانه</a>
        <a @click="isMobileMenuOpen = false" href="#collection">کالکشن جدید</a>
        <a @click="isMobileMenuOpen = false" href="#products">محصولات</a>
        <a @click="isMobileMenuOpen = false" href="#about">درباره ما</a>
        <a @click="isMobileMenuOpen = false" href="#contact">تماس با ما</a>
      </nav>
    </header>

    <!-- Hero -->
    <section id="home" class="mx-auto max-w-[1400px] px-5 pb-12 pt-8 lg:px-12 lg:pt-12">
      <div
        class="grid overflow-hidden rounded-[28px] bg-[#eee5d8] dark:bg-[#302720] lg:grid-cols-2"
      >
        <div class="flex flex-col justify-center px-7 py-14 sm:px-12 lg:px-16 lg:py-20">
          <div
            class="mb-5 flex items-center gap-3 text-xs font-semibold tracking-widest text-[#987456]"
          >
            <span class="h-px w-9 bg-[#987456]"></span>
            NEW SEASON COLLECTION
          </div>

          <h1 class="text-4xl font-extrabold leading-[1.8] sm:text-5xl lg:text-[58px]">
            زیبایی در
            <span class="text-[#926a4d] dark:text-[#c59b78]">سادگی</span>
            <br />
            معنا پیدا می‌کند.
          </h1>

          <p class="mt-5 max-w-md text-sm leading-9 text-[#827264] dark:text-[#b9a999]">
            انتخابی متفاوت از پوشاک زنانه با طراحی ظریف، کیفیت ماندگار و جزئیاتی که استایل تو را خاص
            می‌کنند.
          </p>

          <div class="mt-9 flex flex-wrap items-center gap-4">
            <a
              href="#products"
              class="flex items-center gap-3 rounded-xl bg-[#79543d] px-7 py-4 text-sm font-semibold !text-white transition hover:bg-[#493326]"
            >
              مشاهده محصولات
              <ArrowLeft :size="17" class="text-white" />
            </a>
            <a
              href="#about"
              class="rounded-xl border border-[#b8a28e] px-7 py-4 text-sm transition hover:bg-[#79543d] hover:text-white"
            >
              داستان نخل
            </a>
          </div>

          <div class="mt-12 flex items-center gap-4">
            <div class="flex -space-x-3 space-x-reverse">
              <img
                class="h-9 w-9 rounded-full border-2 border-[#eee5d8] object-cover dark:border-[#302720]"
                src="https://images.unsplash.com/photo-1534528741775-53994a69daeb?w=100"
                alt="مشتری"
              />
              <img
                class="h-9 w-9 rounded-full border-2 border-[#eee5d8] object-cover dark:border-[#302720]"
                src="https://images.unsplash.com/photo-1524504388940-b1c1722653e1?w=100"
                alt="مشتری"
              />
              <img
                class="h-9 w-9 rounded-full border-2 border-[#eee5d8] object-cover dark:border-[#302720]"
                src="https://images.unsplash.com/photo-1531123897727-8f129e1688ce?w=100"
                alt="مشتری"
              />
            </div>
            <div>
              <div class="flex gap-1 text-xs text-[#b58b50]">
                <Star v-for="i in 5" :key="i" :size="12" fill="currentColor" />
              </div>
              <span class="text-[10px] text-[#827264] dark:text-[#b9a999]"
                >انتخابی برای استایل خاص تو</span
              >
            </div>
          </div>
        </div>

        <div class="relative min-h-[380px] lg:min-h-[590px]">
          <img
            src="https://images.unsplash.com/photo-1539109136881-3be0616acf4b?auto=format&fit=crop&w=1400&q=90"
            alt="کالکشن پوشاک زنانه نخل"
            class="absolute inset-0 h-full w-full object-cover object-center"
          />
          <div
            class="absolute bottom-7 left-7 rounded-2xl border border-white/60 bg-white/85 px-5 py-4 text-[#493326] backdrop-blur-md"
          >
            <span class="text-[9px] tracking-widest">NAKHL EDITION</span>
            <p class="mt-1 text-lg font-bold">ظرافت، فراتر از زمان</p>
          </div>
        </div>
      </div>

      <!-- Benefits -->
      <div class="mt-7 grid grid-cols-1 gap-3 sm:grid-cols-3">
        <div
          class="flex items-center gap-4 rounded-2xl border border-[#e7dccf] bg-white/50 px-5 py-5 dark:border-[#40352c] dark:bg-[#29221d]"
        >
          <Truck class="text-[#987456]" :size="25" />
          <div>
            <h3 class="text-sm font-bold">ارسال سریع</h3>
            <p class="mt-1 text-[10px] text-[#958577]">ارسال به سراسر ایران</p>
          </div>
        </div>
        <div
          class="flex items-center gap-4 rounded-2xl border border-[#e7dccf] bg-white/50 px-5 py-5 dark:border-[#40352c] dark:bg-[#29221d]"
        >
          <ShieldCheck class="text-[#987456]" :size="25" />
          <div>
            <h3 class="text-sm font-bold">تضمین کیفیت</h3>
            <p class="mt-1 text-[10px] text-[#958577]">کیفیت در انتخاب و دوخت</p>
          </div>
        </div>
        <div
          class="flex items-center gap-4 rounded-2xl border border-[#e7dccf] bg-white/50 px-5 py-5 dark:border-[#40352c] dark:bg-[#29221d]"
        >
          <Headphones class="text-[#987456]" :size="25" />
          <div>
            <h3 class="text-sm font-bold">پشتیبانی مشتریان</h3>
            <p class="mt-1 text-[10px] text-[#958577]">همراه تو در تمام مراحل</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Collections -->
    <section id="collection" class="mx-auto max-w-[1400px] px-5 py-16 lg:px-12">
      <div class="mb-9 flex flex-wrap items-end justify-between gap-4">
        <div>
          <span class="text-[10px] font-bold tracking-[3px] text-[#987456]">EXPLORE OUR STYLE</span>
          <h2 class="mt-3 text-3xl font-extrabold">دنیای نخل را کشف کن</h2>
        </div>
        <p class="max-w-sm text-xs leading-7 text-[#8d7e70]">
          از لباس‌های روزمره تا انتخاب‌های خاص؛ مجموعه‌ای برای هر سلیقه.
        </p>
      </div>

      <div class="grid grid-cols-1 gap-5 sm:grid-cols-3">
        <button
          @click="selectCategory('manto')"
          class="group relative h-[340px] overflow-hidden rounded-[24px] text-right sm:h-[420px]"
        >
          <img
            src="https://images.unsplash.com/photo-1483985988355-763728e1935b?auto=format&fit=crop&w=900&q=85"
            alt="مانتو و پالتو"
            class="h-full w-full object-cover transition duration-700 group-hover:scale-110"
          />
          <div
            class="absolute inset-0 rounded-[24px] bg-gradient-to-t from-black/75 via-black/5 to-transparent"
          ></div>
          <div class="absolute bottom-7 right-7 text-white">
            <span class="text-[10px] tracking-widest">01 / COLLECTION</span>
            <h3 class="mt-2 text-2xl font-bold">مانتو و پالتو</h3>
            <span class="mt-3 inline-flex items-center gap-2 text-xs text-white">
              مشاهده محصولات <ArrowLeft :size="15" />
            </span>
          </div>
        </button>

        <button
          @click="selectCategory('shirt')"
          class="group relative h-[340px] overflow-hidden rounded-[24px] text-right sm:h-[420px]"
        >
          <img
            src="https://images.unsplash.com/photo-1532453288672-3a27e9be9efd?auto=format&fit=crop&w=900&q=85"
            alt="شومیز و بلوز"
            class="h-full w-full object-cover transition duration-700 group-hover:scale-110"
          />
          <div
            class="absolute inset-0 rounded-[24px] bg-gradient-to-t from-black/75 via-black/5 to-transparent"
          ></div>
          <div class="absolute bottom-7 right-7 text-white">
            <span class="text-[10px] tracking-widest">02 / COLLECTION</span>
            <h3 class="mt-2 text-2xl font-bold">شومیز و بلوز</h3>
            <span class="mt-3 inline-flex items-center gap-2 text-xs text-white">
              مشاهده محصولات <ArrowLeft :size="15" />
            </span>
          </div>
        </button>

        <button
          @click="selectCategory('pants')"
          class="group relative h-[340px] overflow-hidden rounded-[24px] text-right sm:h-[420px]"
        >
          <img
            src="https://images.unsplash.com/photo-1541099649105-f69ad21f3246?auto=format&fit=crop&w=900&q=85"
            alt="شلوار و دامن"
            class="h-full w-full object-cover transition duration-700 group-hover:scale-110"
          />
          <div
            class="absolute inset-0 rounded-[24px] bg-gradient-to-t from-black/75 via-black/5 to-transparent"
          ></div>
          <div class="absolute bottom-7 right-7 text-white">
            <span class="text-[10px] tracking-widest">03 / COLLECTION</span>
            <h3 class="mt-2 text-2xl font-bold">شلوار و دامن</h3>
            <span class="mt-3 inline-flex items-center gap-2 text-xs text-white">
              مشاهده محصولات <ArrowLeft :size="15" />
            </span>
          </div>
        </button>
      </div>
    </section>

    <!-- Products -->
    <section id="products" class="scroll-mt-24 bg-[#f0e9df] py-20 dark:bg-[#29221d]">
      <div class="mx-auto max-w-[1400px] px-5 lg:px-12">
        <div class="mb-9 flex flex-wrap items-end justify-between gap-5">
          <div>
            <span class="text-[10px] font-bold tracking-[3px] text-[#987456]"
              >HANDPICKED FOR YOU</span
            >
            <h2 class="mt-3 text-3xl font-extrabold">محصولات منتخب</h2>
            <p class="mt-3 text-xs text-[#8d7e70] dark:text-[#b9a999]">
              انتخاب‌هایی خاص برای استایلی متفاوت
            </p>
          </div>

          <span
            class="rounded-full bg-[#e5d7c7] px-4 py-2 text-[10px] text-[#79543d] dark:bg-[#40352c] dark:text-[#d3aa86]"
          >
            {{ filteredProducts.length.toLocaleString('fa-IR') }} محصول
          </span>
        </div>

        <!-- Search box -->
        <div
          class="mb-7 flex flex-col gap-4 rounded-2xl border border-[#e1d4c5] bg-[#faf7f1] p-4 dark:border-[#514337] dark:bg-[#342b24] sm:flex-row sm:items-center sm:justify-between sm:p-5"
        >
          <div class="flex items-center gap-3">
            <div
              class="flex h-10 w-10 items-center justify-center rounded-xl bg-[#eee4d8] text-[#79543d] dark:bg-[#49392d] dark:text-[#d3aa86]"
            >
              <SlidersHorizontal :size="18" />
            </div>
            <div>
              <h3 class="text-sm font-bold">محصول مورد نظرت رو پیدا کن</h3>
              <p class="mt-1 text-[10px] text-[#928172]">جستجو در میان محصولات نخل</p>
            </div>
          </div>

          <div
            class="flex w-full items-center gap-3 rounded-xl border border-[#e5d9cb] bg-white px-4 sm:max-w-sm dark:border-[#514337] dark:bg-[#29221d]"
          >
            <Search :size="18" class="shrink-0 text-[#987456]" />
            <input
              v-model="searchQuery"
              type="search"
              placeholder="نام محصول را وارد کن..."
              class="w-full bg-transparent py-3 text-xs outline-none placeholder:text-[#aa9a8a]"
            />
            <button
              v-if="searchQuery"
              @click="searchQuery = ''"
              class="text-[#987456]"
              aria-label="پاک کردن جستجو"
            >
              <X :size="17" />
            </button>
          </div>
        </div>

        <!-- Tabs -->
        <div class="mb-9 flex flex-wrap gap-2">
          <button
            v-for="category in categories"
            :key="category.id"
            @click="activeCategory = category.id"
            :class="
              activeCategory === category.id
                ? 'border-[#79543d] bg-[#79543d] text-white shadow-md'
                : 'border-[#d9cbbb] bg-transparent text-[#806f60] hover:border-[#79543d] hover:text-[#79543d] dark:border-[#514337] dark:text-[#c4b5a6]'
            "
            class="rounded-xl border px-5 py-3 text-xs font-medium transition"
          >
            {{ category.title }}
          </button>
        </div>

        <!-- Products grid -->
        <div
          v-if="filteredProducts.length"
          class="grid grid-cols-2 gap-4 sm:grid-cols-2 sm:gap-6 lg:grid-cols-4"
        >
          <article
            v-for="product in filteredProducts"
            :key="product.id"
            class="group overflow-hidden rounded-[20px] border border-[#e8ddd0] bg-[#faf7f1] transition duration-300 hover:-translate-y-1 hover:shadow-xl dark:border-[#514337] dark:bg-[#342b24]"
          >
            <div class="relative h-[230px] overflow-hidden sm:h-[330px]">
              <img
                :src="product.image"
                :alt="product.name"
                loading="lazy"
                class="h-full w-full object-cover transition duration-700 group-hover:scale-105"
              />

              <span
                v-if="product.badge"
                class="absolute right-3 top-3 rounded-lg bg-[#79543d] px-3 py-1.5 text-[9px] text-white"
              >
                {{ product.badge }}
              </span>

              <span
                v-if="product.stock === 0"
                class="absolute bottom-3 right-3 rounded-lg bg-[#6c3029] px-3 py-1.5 text-[9px] text-white"
              >
                ناموجود
              </span>

              <!-- Like button -->
              <button
                @click="toggleFavorite(product)"
                :class="
                  isFavorite(product.id)
                    ? 'bg-[#79543d] text-white'
                    : 'bg-white/95 text-[#79543d] hover:bg-[#79543d] hover:text-white'
                "
                class="absolute left-3 top-3 flex h-10 w-10 items-center justify-center rounded-xl shadow-md transition"
                :aria-label="
                  isFavorite(product.id) ? 'حذف از علاقه‌مندی‌ها' : 'افزودن به علاقه‌مندی‌ها'
                "
              >
                <Heart :size="18" :fill="isFavorite(product.id) ? 'currentColor' : 'none'" />
              </button>
            </div>

            <div class="p-4 sm:p-5">
              <span class="text-[10px] text-[#9c8774]">{{ product.categoryLabel }}</span>
              <h3 class="mt-2 truncate text-sm font-bold">{{ product.name }}</h3>
              <p class="mt-1 min-h-8 text-[10px] leading-5 text-[#9a8b7d]">
                {{ product.description }}
              </p>

              <div
                class="mt-4 flex flex-wrap items-center justify-between gap-2 border-t border-[#e9dfd3] pt-4 dark:border-[#514337]"
              >
                <div>
                  <p class="text-xs font-extrabold text-[#79543d] dark:text-[#d3aa86]">
                    {{ formatPrice(product.price) }}
                  </p>
                  <p v-if="product.oldPrice" class="mt-1 text-[10px] text-[#a89a8d] line-through">
                    {{ formatPrice(product.oldPrice) }}
                  </p>
                </div>

                <button
                  @click="addToCart(product)"
                  :disabled="product.stock === 0"
                  class="flex items-center gap-2 rounded-xl bg-[#79543d] px-3 py-2.5 text-[10px] font-semibold text-white transition hover:bg-[#493326] disabled:cursor-not-allowed disabled:opacity-40"
                >
                  <Plus :size="14" class="text-white" />
                  افزودن
                </button>
              </div>
            </div>
          </article>
        </div>

        <div
          v-else
          class="rounded-2xl border border-dashed border-[#d5c5b4] py-20 text-center dark:border-[#514337]"
        >
          <Search :size="35" class="mx-auto text-[#a48c75]" />
          <h3 class="mt-4 font-bold">محصولی پیدا نشد!</h3>
          <p class="mt-2 text-xs text-[#928172]">عبارت جستجو یا دسته‌بندی را تغییر بده.</p>
          <button
            @click="((searchQuery = ''), (activeCategory = 'all'))"
            class="mt-5 rounded-xl bg-[#79543d] px-6 py-3 text-xs font-semibold text-white"
          >
            نمایش همه محصولات
          </button>
        </div>
      </div>
    </section>

    <!-- Favorites -->
    <section id="favorites" class="mx-auto max-w-[1400px] scroll-mt-24 px-5 py-20 lg:px-12">
      <div class="mb-9 flex flex-wrap items-center justify-between gap-4">
        <div>
          <span class="text-[10px] font-bold tracking-[3px] text-[#987456]">YOUR FAVORITES</span>
          <h2 class="mt-3 flex items-center gap-3 text-3xl font-extrabold">
            علاقه‌مندی‌های تو
            <Heart :size="25" class="text-[#987456]" />
          </h2>
          <p class="mt-3 text-xs text-[#928172]">محصولاتی که برای خرید بعدی ذخیره کردی.</p>
        </div>
        <span
          class="rounded-full bg-[#eee4d8] px-4 py-2 text-xs text-[#79543d] dark:bg-[#40352c] dark:text-[#d3aa86]"
        >
          {{ favorites.length.toLocaleString('fa-IR') }} مورد
        </span>
      </div>

      <div
        v-if="favoriteProducts.length"
        class="grid grid-cols-2 gap-4 sm:grid-cols-2 sm:gap-6 lg:grid-cols-4"
      >
        <article
          v-for="product in favoriteProducts"
          :key="product.id"
          class="group overflow-hidden rounded-[20px] border border-[#e8ddd0] bg-[#fdfbf7] dark:border-[#514337] dark:bg-[#342b24]"
        >
          <div class="relative h-[230px] overflow-hidden sm:h-[300px]">
            <img
              :src="product.image"
              :alt="product.name"
              class="h-full w-full object-cover transition duration-700 group-hover:scale-105"
            />
            <button
              @click="toggleFavorite(product)"
              class="absolute left-3 top-3 flex h-10 w-10 items-center justify-center rounded-xl bg-[#79543d] text-white shadow-md transition hover:bg-[#493326]"
              aria-label="حذف از علاقه‌مندی‌ها"
            >
              <Heart :size="18" fill="currentColor" />
            </button>
          </div>
          <div class="p-4">
            <span class="text-[10px] text-[#9c8774]">{{ product.categoryLabel }}</span>
            <h3 class="mt-2 text-sm font-bold">{{ product.name }}</h3>
            <div class="mt-4 flex items-center justify-between gap-2">
              <span class="text-xs font-bold text-[#79543d] dark:text-[#d3aa86]">{{
                formatPrice(product.price)
              }}</span>
              <button
                @click="addToCart(product)"
                :disabled="product.stock === 0"
                class="flex items-center gap-1 rounded-lg bg-[#79543d] px-3 py-2 text-[10px] text-white disabled:opacity-40"
              >
                <Plus :size="13" class="text-white" />
                خرید
              </button>
            </div>
          </div>
        </article>
      </div>

      <div
        v-else
        class="rounded-[24px] border border-dashed border-[#d5c5b4] bg-[#fdfbf7] py-16 text-center dark:border-[#514337] dark:bg-[#29221d]"
      >
        <div
          class="mx-auto flex h-16 w-16 items-center justify-center rounded-2xl bg-[#eee4d8] text-[#79543d] dark:bg-[#40352c] dark:text-[#d3aa86]"
        >
          <HeartOff :size="27" />
        </div>
        <h3 class="mt-5 font-bold">هنوز محصولی انتخاب نکردی!</h3>
        <p class="mt-2 text-xs text-[#928172]">با زدن روی قلب محصولات، آن‌ها را اینجا ذخیره کن.</p>
        <button
          @click="selectCategory('all')"
          class="mt-6 rounded-xl bg-[#79543d] px-6 py-3 text-xs font-semibold text-white transition hover:bg-[#493326]"
        >
          مشاهده محصولات
        </button>
      </div>
    </section>

    <!-- Special banner -->
    <section class="mx-auto max-w-[1400px] px-5 py-12 lg:px-12">
      <div class="grid overflow-hidden rounded-[28px] bg-[#4b3528] text-white md:grid-cols-2">
        <div class="flex flex-col justify-center px-8 py-14 sm:px-14 lg:px-20">
          <span class="text-[10px] tracking-[4px] text-[#d5b28f]">SPECIAL SELECTION</span>
          <h2 class="mt-5 text-3xl font-extrabold leading-[1.9] sm:text-4xl">
            استایل متفاوت،
            <br />
            انتخابی ماندگار.
          </h2>
          <p class="mt-5 max-w-sm text-xs leading-8 text-[#d4c1af]">
            گاهی فقط یک انتخاب درست کافیه تا تمام استایلت تغییر کنه. مجموعه ویژه نخل رو ببین.
          </p>
          <a
            href="#products"
            class="mt-8 inline-flex w-fit items-center gap-3 rounded-xl border border-[#d5b28f] px-7 py-3 text-xs text-white transition hover:bg-[#d5b28f] hover:text-[#493326]"
          >
            خرید از کالکشن <ArrowLeft :size="16" />
          </a>
        </div>
        <div class="min-h-[320px]">
          <img
            src="https://images.unsplash.com/photo-1529139574466-a303027c1d8b?auto=format&fit=crop&w=1200&q=85"
            alt="استایل ویژه نخل"
            class="h-full w-full object-cover"
          />
        </div>
      </div>
    </section>

    <!-- About -->
    <section
      id="about"
      class="border-y border-[#e9dfd3] bg-[#f6f0e7] py-20 dark:border-[#40352c] dark:bg-[#241e19]"
    >
      <div class="mx-auto grid max-w-[1400px] items-center gap-12 px-5 md:grid-cols-2 lg:px-16">
        <div class="relative">
          <img
            src="https://images.unsplash.com/photo-1485230895905-ec40ba36b9bc?auto=format&fit=crop&w=1100&q=85"
            alt="درباره بوتیک نخل"
            class="h-[400px] w-full rounded-[24px] object-cover sm:h-[520px]"
          />
          <div
            class="absolute -bottom-6 -left-5 hidden rounded-2xl border border-[#b79b7e] bg-[#faf7f1] px-7 py-6 text-[#493326] sm:block"
          >
            <span class="text-[10px] tracking-widest">NAKHL BOUTIQUE</span>
            <p class="mt-2 text-xl font-bold">با عشق انتخاب شده</p>
          </div>
        </div>

        <div class="py-5">
          <span class="text-[10px] font-bold tracking-[3px] text-[#987456]">OUR STORY</span>
          <h2 class="mt-5 text-3xl font-extrabold leading-[1.9] sm:text-4xl">
            ما به زیبایی
            <span class="text-[#987456]">جزئیات</span>
            باور داریم.
          </h2>
          <p class="mt-6 text-sm leading-9 text-[#877768] dark:text-[#b9a999]">
            نخل از یک ایده ساده شروع شد؛ ایجاد فضایی برای انتخاب لباس‌هایی که هم زیبا باشند و هم حس
            خوبی به تو بدهند.
          </p>
          <p class="mt-3 text-sm leading-9 text-[#877768] dark:text-[#b9a999]">
            ما تلاش می‌کنیم در هر محصول، کیفیت، سادگی و ظرافت را کنار هم قرار دهیم تا انتخاب تو فقط
            یک خرید نباشد؛ بخشی از استایل شخصی‌ات باشد.
          </p>

          <div
            class="mt-8 grid grid-cols-3 gap-5 border-t border-[#dfd2c3] pt-7 dark:border-[#514337]"
          >
            <div>
              <h3 class="text-2xl font-extrabold text-[#79543d] dark:text-[#d3aa86]">01</h3>
              <p class="mt-2 text-[10px] text-[#928172]">انتخاب دقیق</p>
            </div>
            <div>
              <h3 class="text-2xl font-extrabold text-[#79543d] dark:text-[#d3aa86]">02</h3>
              <p class="mt-2 text-[10px] text-[#928172]">کیفیت ماندگار</p>
            </div>
            <div>
              <h3 class="text-2xl font-extrabold text-[#79543d] dark:text-[#d3aa86]">03</h3>
              <p class="mt-2 text-[10px] text-[#928172]">استایل خاص</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Testimonials -->
    <section class="mx-auto max-w-[1400px] px-5 py-20 lg:px-12">
      <div class="text-center">
        <span class="text-[10px] font-bold tracking-[3px] text-[#987456]">CUSTOMER STORIES</span>
        <h2 class="mt-3 text-3xl font-extrabold">تجربه مشتریان نخل</h2>
        <p class="mt-3 text-xs text-[#928172]">اعتماد شما، ارزشمندترین دارایی ماست.</p>
      </div>

      <div
        class="mx-auto mt-12 max-w-3xl rounded-[24px] border border-[#e7dccf] bg-[#fdfbf7] px-7 py-12 text-center dark:border-[#514337] dark:bg-[#29221d] sm:px-16"
      >
        <div class="flex justify-center gap-1 text-[#bd935c]">
          <Star v-for="i in 5" :key="i" :size="16" fill="currentColor" />
        </div>
        <p class="mx-auto mt-7 max-w-xl text-sm leading-9 text-[#766759] dark:text-[#c4b5a6]">
          «{{ testimonials[currentTestimonial].text }}»
        </p>
        <h3 class="mt-7 text-sm font-bold">{{ testimonials[currentTestimonial].name }}</h3>
        <span class="mt-1 block text-[10px] text-[#a08e7c]">{{
          testimonials[currentTestimonial].role
        }}</span>

        <div class="mt-8 flex justify-center gap-3">
          <button
            @click="previousTestimonial"
            class="flex h-10 w-10 items-center justify-center rounded-xl border border-[#d9cbbb] text-[#79543d] transition hover:bg-[#79543d] hover:text-white dark:border-[#514337]"
            aria-label="نظر قبلی"
          >
            <ArrowLeft :size="15" />
          </button>
          <button
            @click="nextTestimonial"
            class="flex h-10 w-10 items-center justify-center rounded-xl border border-[#d9cbbb] text-[#79543d] transition hover:bg-[#79543d] hover:text-white dark:border-[#514337]"
            aria-label="نظر بعدی"
          >
            <ArrowLeft :size="15" class="rotate-180" />
          </button>
        </div>
      </div>
    </section>

    <!-- Newsletter -->
    <section class="bg-[#eae0d3] py-16 dark:bg-[#302720]">
      <div class="mx-auto flex max-w-5xl flex-col items-center px-5 text-center">
        <Sparkles class="text-[#987456]" :size="26" />
        <h2 class="mt-5 text-2xl font-extrabold">از دنیای نخل باخبر باش</h2>
        <p class="mt-3 text-xs text-[#887969] dark:text-[#b9a999]">
          برای اطلاع از کالکشن‌های جدید و پیشنهادهای ویژه عضو خبرنامه شو.
        </p>
        <form
          @submit.prevent="subscribeNewsletter"
          class="mt-7 flex w-full max-w-lg flex-col gap-2 sm:flex-row"
        >
          <input
            v-model="newsletterEmail"
            type="email"
            required
            placeholder="آدرس ایمیل شما"
            class="min-w-0 flex-1 rounded-xl border border-[#d8c9b8] bg-[#faf7f1] px-5 py-4 text-xs text-[#382a20] outline-none focus:border-[#79543d]"
          />
          <button
            type="submit"
            class="flex items-center justify-center gap-2 rounded-xl bg-[#79543d] px-7 py-4 text-xs font-semibold text-white transition hover:bg-[#493326]"
          >
            عضویت <ArrowLeft :size="15" class="text-white" />
          </button>
        </form>
      </div>
    </section>

    <!-- Contact -->
    <section id="contact" class="mx-auto max-w-[1400px] px-5 py-20 lg:px-12">
      <div class="mb-12 text-center">
        <span class="text-[10px] font-bold tracking-[3px] text-[#987456]">CONTACT US</span>
        <h2 class="mt-3 text-3xl font-extrabold">چطور می‌تونیم کمکت کنیم؟</h2>
        <p class="mt-3 text-xs text-[#928172]">سؤال یا پیشنهادی داری؟ خوشحال می‌شیم ازت بشنویم.</p>
      </div>

      <div class="grid gap-10 lg:grid-cols-2">
        <div class="space-y-5">
          <div
            class="flex items-center gap-5 rounded-2xl border border-[#e8ddd0] p-5 dark:border-[#514337]"
          >
            <div
              class="flex h-12 w-12 items-center justify-center rounded-xl bg-[#eee4d8] text-[#79543d] dark:bg-[#3c3027] dark:text-[#d3aa86]"
            >
              <Phone :size="20" />
            </div>
            <div>
              <h3 class="text-sm font-bold">شماره تماس</h3>
              <p class="mt-1 text-xs text-[#928172]">۰۹۱۲۱۲۳۴۵۶۷</p>
            </div>
          </div>
          <div
            class="flex items-center gap-5 rounded-2xl border border-[#e8ddd0] p-5 dark:border-[#514337]"
          >
            <div
              class="flex h-12 w-12 items-center justify-center rounded-xl bg-[#eee4d8] text-[#79543d] dark:bg-[#3c3027] dark:text-[#d3aa86]"
            >
              <Mail :size="20" />
            </div>
            <div>
              <h3 class="text-sm font-bold">ایمیل</h3>
              <p class="mt-1 text-xs text-[#928172]">hello@nakhlboutique.ir</p>
            </div>
          </div>
          <div
            class="flex items-center gap-5 rounded-2xl border border-[#e8ddd0] p-5 dark:border-[#514337]"
          >
            <div
              class="flex h-12 w-12 items-center justify-center rounded-xl bg-[#eee4d8] text-[#79543d] dark:bg-[#3c3027] dark:text-[#d3aa86]"
            >
              <MapPin :size="20" />
            </div>
            <div>
              <h3 class="text-sm font-bold">موقعیت فروشگاه</h3>
              <p class="mt-1 text-xs text-[#928172]">تهران، ایران</p>
            </div>
          </div>
          <div
            class="flex items-center gap-5 rounded-2xl border border-[#e8ddd0] p-5 dark:border-[#514337]"
          >
            <div
              class="flex h-12 w-12 items-center justify-center rounded-xl bg-[#eee4d8] text-[#79543d] dark:bg-[#3c3027] dark:text-[#d3aa86]"
            >
              <Instagram :size="20" />
            </div>
            <div>
              <h3 class="text-sm font-bold">اینستاگرام</h3>
              <p class="mt-1 text-xs text-[#928172]">@nakhl.boutique</p>
            </div>
          </div>
        </div>

        <form
          @submit.prevent="submitContact"
          class="rounded-[24px] border border-[#e8ddd0] bg-[#fdfbf7] p-6 dark:border-[#514337] dark:bg-[#29221d] sm:p-9"
        >
          <div class="grid gap-5 sm:grid-cols-2">
            <div>
              <label class="mb-2 block text-xs text-[#8e7d6d]">نام و نام خانوادگی *</label>
              <input
                v-model="contactForm.name"
                required
                class="w-full rounded-xl border border-[#e4d8ca] bg-transparent px-4 py-3 text-xs outline-none focus:border-[#79543d] dark:border-[#514337]"
                placeholder="نام شما"
              />
            </div>
            <div>
              <label class="mb-2 block text-xs text-[#8e7d6d]">شماره تماس *</label>
              <input
                v-model="contactForm.phone"
                required
                type="tel"
                class="w-full rounded-xl border border-[#e4d8ca] bg-transparent px-4 py-3 text-xs outline-none focus:border-[#79543d] dark:border-[#514337]"
                placeholder="شماره تماس"
              />
            </div>
          </div>

          <div class="mt-5">
            <label class="mb-2 block text-xs text-[#8e7d6d]">موضوع پیام</label>
            <input
              v-model="contactForm.subject"
              class="w-full rounded-xl border border-[#e4d8ca] bg-transparent px-4 py-3 text-xs outline-none focus:border-[#79543d] dark:border-[#514337]"
              placeholder="موضوع پیام شما"
            />
          </div>

          <div class="mt-5">
            <label class="mb-2 block text-xs text-[#8e7d6d]">متن پیام *</label>
            <textarea
              v-model="contactForm.message"
              required
              rows="5"
              class="w-full resize-none rounded-xl border border-[#e4d8ca] bg-transparent px-4 py-3 text-xs outline-none focus:border-[#79543d] dark:border-[#514337]"
              placeholder="پیامت رو اینجا بنویس..."
            ></textarea>
          </div>

          <button
            type="submit"
            class="mt-5 flex w-full items-center justify-center gap-3 rounded-xl bg-[#79543d] py-4 text-xs font-semibold text-white transition hover:bg-[#493326]"
          >
            ارسال پیام <Send :size="15" class="text-white" />
          </button>
        </form>
      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-[#30241d] text-[#f5eee5]">
      <div
        class="mx-auto grid max-w-[1400px] gap-12 px-5 py-16 sm:grid-cols-2 lg:grid-cols-4 lg:px-12"
      >
        <div class="lg:col-span-2">
          <a href="#home" class="flex items-center gap-3">
            <div
              class="flex h-11 w-11 items-center justify-center rounded-2xl bg-[#987456] text-xl font-bold text-white"
            >
              ن
            </div>
            <div>
              <h2 class="text-xl font-bold">بوتیک نخل</h2>
              <span class="text-[9px] tracking-[3px] text-[#b9a18a]">NAKHL BOUTIQUE</span>
            </div>
          </a>
          <p class="mt-6 max-w-sm text-xs leading-8 text-[#c4b3a3]">
            نخل، انتخابی برای سلیقه‌های خاص؛ همراه تو در ساخت استایلی زیبا، ساده و ماندگار.
          </p>
          <div class="mt-6 flex gap-3">
            <a
              href="#"
              aria-label="اینستاگرام"
              class="flex h-10 w-10 items-center justify-center rounded-xl border border-[#665346] transition hover:bg-[#987456]"
              ><Instagram :size="17"
            /></a>
            <a
              href="#"
              aria-label="تلگرام"
              class="flex h-10 w-10 items-center justify-center rounded-xl border border-[#665346] transition hover:bg-[#987456]"
              ><Send :size="17"
            /></a>
          </div>
        </div>

        <div>
          <h3 class="mb-6 text-sm font-bold">دسترسی سریع</h3>
          <ul class="space-y-4 text-xs text-[#c4b3a3]">
            <li><a href="#home" class="transition hover:text-white">صفحه اصلی</a></li>
            <li><a href="#products" class="transition hover:text-white">فروشگاه</a></li>
            <li><a href="#about" class="transition hover:text-white">درباره ما</a></li>
            <li><a href="#contact" class="transition hover:text-white">تماس با ما</a></li>
          </ul>
        </div>

        <div>
          <h3 class="mb-6 text-sm font-bold">راهنمای مشتریان</h3>
          <ul class="space-y-4 text-xs text-[#c4b3a3]">
            <li><a href="#contact" class="transition hover:text-white">راهنمای خرید</a></li>
            <li><a href="#contact" class="transition hover:text-white">شرایط ارسال</a></li>
            <li><a href="#contact" class="transition hover:text-white">پیگیری سفارش</a></li>
            <li><a href="#contact" class="transition hover:text-white">سؤالات متداول</a></li>
          </ul>
        </div>
      </div>

      <div class="border-t border-[#554438] px-5 py-6 text-center text-[10px] text-[#b9a797]">
        تمامی حقوق برای بوتیک نخل محفوظ است © ۱۴۰۵
      </div>
    </footer>

    <!-- Overlay -->
    <Transition name="fade">
      <div
        v-if="isCartOpen || isFavoritesOpen"
        @click="((isCartOpen = false), (isFavoritesOpen = false))"
        class="fixed inset-0 z-50 bg-black/50 backdrop-blur-[2px]"
      ></div>
    </Transition>

    <!-- Cart drawer -->
    <Transition name="drawer">
      <aside
        v-if="isCartOpen"
        class="fixed left-0 top-0 z-[60] flex h-dvh w-full max-w-[420px] flex-col bg-[#faf7f1] text-[#382a20] shadow-2xl dark:bg-[#29221d] dark:text-[#f5ede4]"
      >
        <div
          class="flex items-center justify-between border-b border-[#e7dccf] p-6 dark:border-[#514337]"
        >
          <div>
            <h3 class="text-lg font-bold">سبد خرید</h3>
            <p class="mt-1 text-[10px] text-[#9b8b7b]">
              {{ cartCount.toLocaleString('fa-IR') }} محصول
            </p>
          </div>
          <button
            @click="isCartOpen = false"
            class="flex h-9 w-9 items-center justify-center rounded-xl border border-[#e5d9cb] dark:border-[#514337]"
            aria-label="بستن سبد"
          >
            <X :size="18" />
          </button>
        </div>

        <div class="flex-1 overflow-y-auto p-6">
          <div
            v-if="cartItems.length === 0"
            class="flex h-full flex-col items-center justify-center text-center"
          >
            <ShoppingBag :size="45" class="text-[#b7a38e]" />
            <h3 class="mt-5 font-bold">سبد خریدت خالیه!</h3>
            <p class="mt-2 text-xs text-[#9b8b7b]">هنوز محصولی انتخاب نکردی.</p>
            <button
              @click="isCartOpen = false"
              class="mt-6 rounded-xl bg-[#79543d] px-6 py-3 text-xs font-semibold text-white"
            >
              مشاهده محصولات
            </button>
          </div>

          <div v-else class="space-y-5">
            <div
              v-for="item in cartItems"
              :key="item.id"
              class="flex gap-4 border-b border-[#e7dccf] pb-5 dark:border-[#514337]"
            >
              <img :src="item.image" :alt="item.name" class="h-28 w-20 rounded-xl object-cover" />
              <div class="flex flex-1 flex-col justify-between">
                <div class="flex justify-between gap-2">
                  <div>
                    <h4 class="text-xs font-bold">{{ item.name }}</h4>
                    <p class="mt-2 text-[10px] text-[#987456]">{{ formatPrice(item.price) }}</p>
                  </div>
                  <button
                    @click="removeFromCart(item.id)"
                    class="text-[#9b8b7b] hover:text-red-500"
                    aria-label="حذف محصول"
                  >
                    <Trash2 :size="16" />
                  </button>
                </div>
                <div class="flex items-center gap-3">
                  <button
                    @click="changeQuantity(item.id, -1)"
                    class="flex h-8 w-8 items-center justify-center rounded-lg border border-[#dfd2c3]"
                    aria-label="کاهش تعداد"
                  >
                    <Minus :size="13" />
                  </button>
                  <span class="text-xs font-bold">{{ item.quantity.toLocaleString('fa-IR') }}</span>
                  <button
                    @click="changeQuantity(item.id, 1)"
                    class="flex h-8 w-8 items-center justify-center rounded-lg border border-[#dfd2c3]"
                    aria-label="افزایش تعداد"
                  >
                    <Plus :size="13" />
                  </button>
                </div>
              </div>
            </div>
          </div>
        </div>

        <div v-if="cartItems.length" class="border-t border-[#e7dccf] p-6 dark:border-[#514337]">
          <div class="mb-5 flex items-center justify-between text-sm font-bold">
            <span>مجموع سفارش</span>
            <span class="text-[#79543d] dark:text-[#d3aa86]">{{ formatPrice(cartTotal) }}</span>
          </div>
          <button
            @click="checkout"
            class="flex w-full items-center justify-center gap-3 rounded-xl bg-[#79543d] py-4 text-xs font-semibold text-white transition hover:bg-[#493326]"
          >
            تکمیل سفارش <ArrowLeft :size="16" class="text-white" />
          </button>
          <p class="mt-3 text-center text-[10px] text-[#9b8b7b]">
            هزینه ارسال در مرحله بعد محاسبه می‌شود.
          </p>
        </div>
      </aside>
    </Transition>

    <!-- Favorites drawer -->
    <Transition name="drawer">
      <aside
        v-if="isFavoritesOpen"
        class="fixed left-0 top-0 z-[60] flex h-dvh w-full max-w-[420px] flex-col bg-[#faf7f1] text-[#382a20] shadow-2xl dark:bg-[#29221d] dark:text-[#f5ede4]"
      >
        <div
          class="flex items-center justify-between border-b border-[#e7dccf] p-6 dark:border-[#514337]"
        >
          <div>
            <h3 class="text-lg font-bold">علاقه‌مندی‌های من</h3>
            <p class="mt-1 text-[10px] text-[#9b8b7b]">
              {{ favorites.length.toLocaleString('fa-IR') }} محصول ذخیره شده
            </p>
          </div>
          <button
            @click="isFavoritesOpen = false"
            class="flex h-9 w-9 items-center justify-center rounded-xl border border-[#e5d9cb] dark:border-[#514337]"
            aria-label="بستن علاقه‌مندی‌ها"
          >
            <X :size="18" />
          </button>
        </div>

        <div class="flex-1 overflow-y-auto p-5">
          <div
            v-if="favoriteProducts.length === 0"
            class="flex h-full flex-col items-center justify-center text-center"
          >
            <HeartOff :size="42" class="text-[#b7a38e]" />
            <h3 class="mt-5 font-bold">لیستت خالیه!</h3>
            <p class="mt-2 text-xs text-[#9b8b7b]">محصولات مورد علاقه‌ات رو با قلب ذخیره کن.</p>
            <button
              @click="((isFavoritesOpen = false), selectCategory('all'))"
              class="mt-6 rounded-xl bg-[#79543d] px-6 py-3 text-xs font-semibold text-white"
            >
              مشاهده محصولات
            </button>
          </div>

          <div v-else class="space-y-4">
            <div
              v-for="product in favoriteProducts"
              :key="product.id"
              class="flex gap-4 rounded-2xl border border-[#e7dccf] p-3 dark:border-[#514337]"
            >
              <img
                :src="product.image"
                :alt="product.name"
                class="h-24 w-20 rounded-xl object-cover"
              />
              <div class="flex min-w-0 flex-1 flex-col justify-between">
                <div>
                  <h4 class="truncate text-xs font-bold">{{ product.name }}</h4>
                  <p class="mt-2 text-[10px] text-[#79543d] dark:text-[#d3aa86]">
                    {{ formatPrice(product.price) }}
                  </p>
                </div>
                <div class="flex items-center gap-2">
                  <button
                    @click="addToCart(product)"
                    :disabled="product.stock === 0"
                    class="rounded-lg bg-[#79543d] px-3 py-2 text-[10px] font-semibold text-white disabled:opacity-40"
                  >
                    افزودن به سبد
                  </button>
                  <button
                    @click="toggleFavorite(product)"
                    class="flex h-8 w-8 items-center justify-center rounded-lg border border-[#dfd2c3] text-[#79543d]"
                    aria-label="حذف علاقه‌مندی"
                  >
                    <Trash2 :size="14" />
                  </button>
                </div>
              </div>
            </div>
          </div>
        </div>
      </aside>
    </Transition>

    <!-- Toast -->
    <Transition name="fade">
      <div
        v-if="toastVisible"
        class="fixed bottom-6 right-5 z-[100] flex items-center gap-3 rounded-xl bg-[#493326] px-5 py-4 text-xs text-white shadow-xl"
      >
        <Check :size="17" class="text-[#d3aa86]" />
        {{ toastMessage }}
      </div>
    </Transition>
  </div>
</template>

<style>
html {
  scroll-behavior: smooth;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.25s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

.drawer-enter-active,
.drawer-leave-active {
  transition: transform 0.3s ease;
}

.drawer-enter-from,
.drawer-leave-to {
  transform: translateX(-100%);
}
</style>
