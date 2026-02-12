<template>
  <div class="main">
    <div class="container">
      <header class="header">
        <div class="headerLeft">
          <p class="headerLeftText">{{ text }}</p>
          <h1 class="headerLeftTitle">Почему мне доверяют своё состояние</h1>
        </div>
        <div v-if="!shouldHide" class="headerRight">
          <p class="headerRightText">
            Комплексный подход к психике и сну, понятные объяснения и чёткий
            план действий. Консультации проходят очно и онлайн, в удобном для
            вас формате.
          </p>
        </div>
      </header>
      <section class="content-grid">
        <div class="grid grid-cols-1 xl:grid-cols-12 gap-5">
          <!-- 1. Комплексный подход - 660px (7 колонок) -->
          <div
            class="col-span-1 xl:col-span-5 row-span-1 bg-[#8945F7] rounded-[50px] p-8 text-white relative overflow-hidden min-h-[280px]"
          >
            <div class="relative z-10 max-w-[363px]">
              <h3 class="text-2xl font-semibold mb-2.5">Комплексный подход</h3>
              <p class="text-lg opacity-90 leading-tight">
                Работа с психикой и сном для поиска истинной причины состояния.
              </p>
            </div>
            <!-- Мобилка: center, Десктоп: end -->
            <div
              class="absolute right-0 w-full h-[100%] flex items-center justify-center bottom-[-50px] xl:items-end xl:justify-end xl:bottom-[-60px]"
            >
              <img
                src="@/assets/images/1.webp"
                alt=""
                class="max-w-full max-h-full object-contain object-bottom-right"
              />
            </div>
          </div>

          <!-- 2. Индивидуальный план - 440px (5 колонок) -->
          <div
            class="col-span-1 xl:col-span-3 row-span-1 bg-[#C8B6FF] rounded-[50px] p-8 text-white relative overflow-hidden min-h-[280px]"
          >
            <div class="relative z-10 max-w-[363px]">
              <h3 class="text-2xl font-semibold mb-2.5">Индивидуальный план</h3>
              <p class="text-lg opacity-90 leading-tight">
                Чёткие персональные рекомендации и пошаговые действия.
              </p>
            </div>
            <!-- Мобилка: center, bottom-[-50px], Десктоп: end, bottom-[-50px] -->
            <div
              class="absolute right-0 w-full h-[100%] flex items-center justify-center xl:items-end xl:justify-end bottom-[-70px]"
            >
              <img
                src="@/assets/images/2.webp"
                alt=""
                class="max-w-full max-h-full object-contain object-bottom-right"
              />
            </div>
          </div>

          <!-- 3. Очно и онлайн - правый блок на 2 ряда (4 колонки) -->
          <div
            class="col-span-1 xl:col-span-4 row-span-1 xl:row-span-2 bg-[#8945F7] rounded-[50px] p-8 text-white relative overflow-hidden min-h-[466px] xl:min-h-[580px] h-[466px] xl:h-auto"
          >
            <div class="relative z-10 max-w-[363px]">
              <h3 class="text-2xl font-semibold mb-2.5">Очно и онлайн</h3>
              <p class="text-lg opacity-90 leading-tight">
                Консультации в клинике или дистанционно из любой точки мира.
              </p>
            </div>

            <!-- Эффект блюра/свечения -->
            <div
              class="absolute bottom-0 right-0 w-full h-full pointer-events-none glow-effect"
            ></div>

            <!-- Картинка глобуса -->
            <div
              class="absolute right-0 w-full flex items-center justify-center bottom-[-60px] h-[100%] xl:bottom-0 xl:h-[80%] xl:items-center xl:justify-center z-20"
            >
              <img
                src="@/assets/images/5.webp"
                alt=""
                class="max-w-full max-h-full object-contain object-bottom-right relative z-20"
              />
            </div>
          </div>

          <!-- 4. Понятная логика лечения - 440px (5 колонок) во втором ряду слева -->
          <div
            class="col-span-1 xl:col-span-3 row-span-1 bg-[#C8B6FF] rounded-[50px] p-8 text-white relative overflow-hidden min-h-[280px]"
          >
            <div class="relative z-10 max-w-[363px]">
              <h3 class="text-2xl font-semibold mb-2.5">
                Понятная логика лечения
              </h3>
              <p class="text-lg opacity-90 leading-tight">
                Каждый шаг объясняется и согласуется с вами.
              </p>
            </div>
            <!-- Мобилка: center, bottom-[-40px], Десктоп: center, bottom-[-40px] -->
            <div
              class="absolute right-0 w-full h-[100%] flex items-center justify-center xl:items-center xl:justify-center bottom-[-70px]"
            >
              <img
                src="@/assets/images/3.webp"
                alt=""
                class="max-w-full max-h-full object-contain object-bottom-right"
              />
            </div>
          </div>

          <!-- 5. Точная диагностика - 660px (7 колонок) во втором ряду справа -->
          <div
            class="col-span-1 xl:col-span-5 row-span-1 bg-[#8945F7] xl:bg-white rounded-[50px] p-8 text-white xl:text-black relative overflow-hidden min-h-[280px] shadow-lg"
          >
            <div class="relative z-10 max-w-[363px]">
              <h3 class="text-2xl font-semibold mb-2.5">Точная диагностика</h3>
              <p class="text-lg leading-tight">
                Оценка сна, тревоги и настроения с подбором стратегии помощи.
              </p>
            </div>
            <!-- Мобилка: center, Десктоп: end -->
            <div
              class="absolute right-0 w-full h-[100%] flex items-center justify-center xl:items-end xl:justify-end bottom-[-70px]"
            >
              <img
                src="@/assets/images/4.webp"
                alt=""
                class="max-w-full max-h-full object-contain object-bottom-right"
              />
            </div>
          </div>
        </div>
      </section>
      <section
        class="md:flex bg-[#F7F4FF] rounded-[50px] relative overflow-hidden p-8 md:p-16 gap-8 md:gap-16"
      >
        <!-- Левая часть - 50% -->
        <div class="flex-1 md:w-1/2 flex flex-col xl:justify-between">
          <div class="formLeftText mb-7">
            <h2
              class="text-3xl md:text-4xl lg:text-5xl mb-3 text-black font-medium"
            >
              Давайте поговорим
            </h2>
            <p
              class="text-lg md:text-xl text-[#565656] font-onest font-normal max-w-[358px] md:text-center"
            >
              Оставьте несколько слов о своём сне или самочувствии.
            </p>
          </div>
          <div class="formLeftImg">
            <img
              src="@/assets/images/6.webp"
              alt=""
              class="max-w-full h-auto object-contain"
            />
          </div>
          <div class="glow-effect-bottom"></div>
        </div>

        <!-- Правая часть - 50% (форма) -->
        <div
          class="flex-1 md:w-1/2 bg-[#8945F7] rounded-[40px] p-6 md:p-14 shadow-lg"
        >
          <form class="formRight" @submit.prevent="handleSubmit">
            <!-- Имя -->
            <div class="inputContainer">
              <img
                v-if="!formData.name"
                class="inputImg"
                src="@/assets/images/user.svg"
                alt=""
              />
              <input
                v-model="formData.name"
                class="input"
                :class="{ 'error-border': errors.name }"
                type="text"
                placeholder="Ваше имя"
                @blur="validateField('name')"
              />
              <span v-if="errors.name" class="error-text">{{
                errors.name
              }}</span>
            </div>

            <!-- Телефон с маской -->
            <div class="inputContainer">
              <img class="inputImg" src="@/assets/images/call.svg" alt="" />
              <input
                v-model="formData.phone"
                class="input inputPhone"
                :class="{ 'error-border': errors.phone }"
                type="tel"
                placeholder="+7 000 000-00-00"
                @input="handlePhoneInput"
                @focus="handlePhoneFocus"
                @blur="handlePhoneBlur"
              />
              <span v-if="errors.phone" class="error-text">{{
                errors.phone
              }}</span>
            </div>

            <!-- Сообщение -->
            <div class="inputContainer">
              <textarea
                v-model="formData.message"
                rows="4"
                placeholder="Сообщение"
                class="w-full px-6 py-5 bg-gray-50 rounded-2xl border border-gray-200 text-gray-800 placeholder-gray-400 resize-none"
                :class="{ 'error-border': errors.message }"
                @blur="validateField('message')"
              ></textarea>
              <span v-if="errors.message" class="error-text">{{
                errors.message
              }}</span>
            </div>

            <!-- Чекбокс -->
            <div class="flex items-start gap-3 mb-8">
              <input
                type="checkbox"
                id="consent"
                class="hidden peer"
                v-model="isChecked"
              />
              <label
                for="consent"
                class="custom-checkbox"
                :class="{ checked: isChecked }"
              >
                <svg
                  v-if="isChecked"
                  class="check-icon"
                  viewBox="0 0 12 12"
                  fill="none"
                >
                  <path
                    d="M10 3L4.5 8.5L2 6"
                    stroke="currentColor"
                    stroke-width="1.5"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  />
                </svg>
              </label>
              <label
                for="consent"
                class="font-onest text-xl text-white font-normal"
              >
                Я даю согласие на обработку данных в соответствии с Политикой
                конфиденциальности
              </label>
            </div>
            <span v-if="errors.consent" class="error-text block mb-4">{{
              errors.consent
            }}</span>

            <!-- Кнопка -->
            <button type="submit" class="submitButton" :disabled="isSubmitting">
              {{ isSubmitting ? "Отправка..." : "Отправить" }}
            </button>
          </form>
        </div>
      </section>
    </div>
  </div>
</template>

<script setup lang="ts">
const text = ref("Почему я?");
const shouldHide = ref(false);

const checkResize = () => {
  if (window.innerWidth < 1280) {
    text.value = "С чем я работаю";
    shouldHide.value = true;
  } else {
    text.value = "Почему я?";
    shouldHide.value = false;
  }
};

onMounted(() => {
  window.addEventListener("resize", checkResize);
});

onUnmounted(() => {
  if (import.meta.client) {
    window.removeEventListener("resize", checkResize);
  }
});

const formData = ref({
  name: "",
  phone: "+7",
  message: "",
});

const isSubmitting = ref(false);

const errors = reactive({
  name: "",
  phone: "",
  message: "",
  consent: "",
});

// Маска телефона
const formatPhoneNumber = (value: string) => {
  if (!value) return "+7";

  let numbers = value.replace(/\D/g, "");

  if (numbers.startsWith("7") || numbers.startsWith("8")) {
    numbers = numbers.substring(1);
  }

  numbers = numbers.substring(0, 10);

  let formatted = "+7";

  if (numbers.length > 0) {
    formatted += " " + numbers.substring(0, 3);
  }
  if (numbers.length > 3) {
    formatted += " " + numbers.substring(3, 6);
  }
  if (numbers.length > 6) {
    formatted += "-" + numbers.substring(6, 8);
  }
  if (numbers.length > 8) {
    formatted += "-" + numbers.substring(8, 10);
  }

  return formatted;
};

const handlePhoneInput = (e: Event) => {
  const target = e.target as HTMLInputElement;
  let value = target.value;

  if (!value || value === "+" || value === "+7") {
    formData.value.phone = "+7";
    return;
  }

  formData.value.phone = formatPhoneNumber(value);
};

// Обработка фокуса на телефоне
const handlePhoneFocus = (e: FocusEvent) => {
  if (formData.value.phone === "+7" || !formData.value.phone) {
    formData.value.phone = "+7";
  }
  // Ставим курсор в конец
  setTimeout(() => {
    const input = e.target as HTMLInputElement;
    const length = input.value.length;
    input.setSelectionRange(length, length);
  }, 0);
};

const handlePhoneBlur = () => {
  if (formData.value.phone === "+7" || !formData.value.phone) {
    formData.value.phone = "+7";
  }
  validateField("phone");
};

// Валидация полей
const validateField = (field: string) => {
  switch (field) {
    case "name":
      if (!formData.value.name.trim()) {
        errors.name = "Введите имя";
      } else if (formData.value.name.trim().length < 2) {
        errors.name = "Имя должно содержать минимум 2 символа";
      } else {
        errors.name = "";
      }
      break;

    case "phone":
      const phone = formData.value.phone.replace(/\D/g, "");
      if (phone.length < 11) {
        errors.phone = "Введите полный номер телефона";
      } else {
        errors.phone = "";
      }
      break;

    case "message":
      if (!formData.value.message.trim()) {
        errors.message = "Введите сообщение";
      } else {
        errors.message = "";
      }
      break;
  }
};

const validateForm = () => {
  let isValid = true;

  validateField("name");
  validateField("phone");
  validateField("message");

  if (!isChecked.value) {
    errors.consent = "Необходимо согласие на обработку данных";
    isValid = false;
  } else {
    errors.consent = "";
  }

  if (errors.name || errors.phone || errors.message) {
    isValid = false;
  }

  return isValid;
};

// Отправка формы
const handleSubmit = async () => {
  if (!validateForm()) return;

  isSubmitting.value = true;

  try {
    console.log("Отправка формы:", {
      ...formData.value,
      consent: isChecked.value,
    });

    await new Promise((resolve) => setTimeout(resolve, 1000));

    formData.value = {
      name: "",
      phone: "+7",
      message: "",
    };
    isChecked.value = false;

    alert("Форма успешно отправлена!");
  } catch (error) {
    console.error("Ошибка отправки:", error);
    alert("Произошла ошибка при отправке");
  } finally {
    isSubmitting.value = false;
  }
};
const isChecked = ref(false);
</script>

<style lang="scss" scoped>
.main {
  padding: 129px 82px;
  @media (max-width: 768px) {
    padding: 64px 16px;
  }
}

.container {
  max-width: 1756px;
  margin: 0 auto;
}

.content-grid {
  margin-bottom: 100px;
}

.cards-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: auto auto;
  gap: 20px;

  @media (max-width: 1024px) {
    grid-template-columns: repeat(2, 1fr);
  }

  @media (max-width: 768px) {
    grid-template-columns: 1fr;
    gap: 16px;
  }
}

.glow-effect {
  background: radial-gradient(
    circle at bottom right,
    rgba(255, 255, 255, 0.8) 35%,
    rgba(255, 255, 255, 0.5) 40%,
    rgba(255, 255, 255, 0.6) 40%,
    transparent 70%
  );
  filter: blur(60px);
  z-index: 15;
}

.glow-effect-bottom {
  position: absolute;
  bottom: -15%;
  left: -2%;
  width: 400px;
  height: 400px;
  background: radial-gradient(
    circle at bottom left,
    rgba(137, 69, 247, 0.6) 40%,
    rgba(137, 69, 247, 0.6) 40%,
    rgba(137, 69, 247, 0.6) 40%,
    transparent 80%
  );
  filter: blur(50px);
  border-radius: 50%;
  z-index: 0;
  pointer-events: none;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 80px;
  @media (max-width: 768px) {
    margin-bottom: 40px;
  }
  &Left {
    max-width: 495px;
    &Title {
      font-family: "Inter";
      font-style: normal;
      font-weight: 500;
      font-size: 44px;
      line-height: 100%;
      color: #000000;
      @media (max-width: 767px) {
        font-size: 24px;
        line-height: 100%;
      }
    }
    &Text {
      font-family: "Inter";
      font-style: normal;
      font-weight: 600;
      font-size: 24px;
      line-height: 29px;
      color: #8945f7;
      margin-bottom: 8px;
      @media (max-width: 767px) {
        font-size: 16px;
        line-height: 100%;
        text-transform: uppercase;
      }
    }
  }
  &Right {
    max-width: 563px;
    &Text {
      font-family: "Inter";
      font-style: normal;
      font-weight: 400;
      font-size: 22px;
      line-height: 100%;
      color: #000000;
    }
  }
}

.formLeft {
  &Text {
    display: flex;
    flex-direction: column;
    align-items: center;
  }
}

.input {
  background-color: white;
  padding: 22px;
  width: 100%;
  border-radius: 25px;
  &::placeholder {
    padding-left: 40px;
  }
  &Phone {
    padding-left: 55px;
  }
  &Img {
    position: absolute;
    top: 23px;
    left: 25px;
  }
  &Container {
    position: relative;
    margin-bottom: 24px;
  }
}

.custom-checkbox {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 21px;
  height: 21px;
  min-width: 21px;
  border: 1.4px solid #ffffff;
  border-radius: 90px;
  background: transparent;
  cursor: pointer;
  transition: all 0.2s ease;
  margin-top: 2px;
  position: relative;
}

.custom-checkbox.checked {
  background: #8945f7;
  border-color: #8945f7;
}

/* Иконка галочки */
.check-icon {
  width: 12px;
  height: 12px;
  color: white; /* Белая галочка */
}

/* Ссылка на политику */
.privacy-link {
  color: #8945f7;
  font-weight: 500;
  text-decoration: none;
  transition: text-decoration 0.2s;
}

.privacy-link:hover {
  text-decoration: underline;
}

.submitButton {
  background-color: #ffffff;
  color: #8945f7;
  padding: 18px;
  border-radius: 40px;
  width: 100%;
  transition: all 0.2s ease;
}

.submitButton:hover {
  background-color: #c07dc9;
  color: #ffffff;
}

.error-text {
  color: rgb(255, 0, 0);
}
</style>
