<template>
  <div class="custom-grid">
    <div class="col-span-12">
      <p class="font-medium">{{ $t("subject_type") }}</p>
      <div class="btn-wrap">
        <button
        v-for="type in subjectTypes" :key="type"
          type="button"
          @click="currentSubjectType = type"
          class="btn"
          :class="currentSubjectType === type ? 'btn-primary' : 'btn-light'"
        >
          <i v-if="currentSubjectType === type" class="pi pi-check"></i>
          {{ $t(type) }}
        </button>
      </div>
    </div>

    <div class="col-span-12">
      <div class="custom-grid">
        <div class="col-span-12">
          <p class="font-medium mb-0">{{ $t("personal_data") }}</p>
        </div>
        <div class="col-span-12 lg:col-span-3">
          <div class="form-group-border active">
            <i class="pi pi-user"></i>
            <input
              name="last_name"
              :value="authUser.last_name"
              disabled
              type="text"
              placeholder=" "
            />
            <label :class="{ 'label-error': errors.last_name }">
              {{
                errors.last_name ? errors.last_name[0] : $t("form.last_name")
              }}
            </label>
          </div>
        </div>
        <div class="col-span-12 lg:col-span-3">
          <div class="form-group-border active">
            <i class="pi pi-user"></i>
            <input
              name="name"
              :value="authUser.first_name"
              disabled
              type="text"
              placeholder=" "
            />
            <label :class="{ 'label-error': errors.name }">
              {{ errors.name ? errors.name[0] : $t("form.name") }}
            </label>
          </div>
        </div>
        <div class="col-span-12 lg:col-span-3">
          <div class="form-group-border active">
            <i class="pi pi-user"></i>
            <input
              name="patronymic"
              :value="authUser.given_name"
              disabled
              type="text"
              placeholder=" "
            />
            <label :class="{ 'label-error': errors.patronymic }">
              {{
                errors.patronymic ? errors.patronymic[0] : $t("form.patronymic")
              }}
            </label>
          </div>
        </div>
        <div class="col-span-12 lg:col-span-3">
          <div class="form-group-border active">
            <i class="pi pi-user"></i>
            <input
              name="iin"
              :value="authUser.iin"
              disabled
              type="number"
              placeholder=" "
            />
            <label :class="{ 'label-error': errors.iin }">
              {{ errors.iin ? errors.iin[0] : $t("form.iin") }}
            </label>
          </div>
        </div>

        <div
          v-for="(level, index) in selections"
          :key="index"
          class="col-span-12 lg:col-span-4"
        >
          <div class="form-group-border select active label-active">
            <i :class="labels[index].icon"></i>
            <select
              v-model="level.selectedId"
              @change="onSelectLocation(index)"
              :name="index === selections.length - 1 ? 'location_id' : null"
            >
              <option disabled value="">
                {{ $t("form.select_a_point") }}
              </option>
              <option
                v-for="option in level.options"
                :key="option.location_id"
                :value="option.location_id"
              >
                {{ option.location_name }}
              </option>
            </select>
            <label :class="{ 'label-error': errors.location_id }">
              {{
                errors.location_id ? errors.location_id[0] : labels[index].title
              }}
            </label>
          </div>
        </div>

        <div class="col-span-12">
          <div class="custom-grid">
            <div class="col-span-12 lg:col-span-4">
              <div class="form-group-border active">
                <i class="bi bi-signpost-split"></i>
                <input name="street" placeholder=" " />
                <label :class="{ 'label-error': errors.street }">
                  {{ errors.street ? errors.street[0] : $t("form.street") }}
                </label>
              </div>
            </div>

            <div class="col-span-12 lg:col-span-4">
              <div class="form-group-border active">
                <i class="pi pi-home"></i>
                <input name="home" type="number" placeholder=" " />
                <label :class="{ 'label-error': errors.home }">
                  {{ errors.home ? errors.home[0] : $t("form.house") }}
                </label>
              </div>
            </div>

            <div class="col-span-12 lg:col-span-4">
              <div class="form-group-border active">
                <i class="bi bi-door-open"></i>
                <input name="flat" type="number" placeholder=" " />
                <label>
                  {{ errors.flat ? errors.flat[0] : $t("form.flat") }}
                </label>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div v-if="currentSubjectType === 'legal_entity'" class="col-span-12">
      <div class="custom-grid">
        <div class="col-span-12">
          <p class="font-medium mb-0">{{ $t("legal_entity_data") }}</p>
        </div>
      </div>
    </div>
  </div>
</template>
<script setup>
const authUser = useSanctumUser();

const subjectTypes = ref(["natural_person", "legal_entity"]);

const currentSubjectType = ref(subjectTypes.value[0]);

const props = defineProps({
  errors: {
    type: Object,
    required: true,
  },
  locations: {
    type: Object,
    required: true,
  },
});

const { errors, locations } = toRefs(props);

const selections = ref([]);

const onSelectLocation = (levelIndex) => {
  const selectedLevel = selections.value[levelIndex];
  const selectedOption = selectedLevel.options.find(
    (opt) => opt.location_id === selectedLevel.selectedId
  );

  // Удалить все уровни ниже текущего
  selections.value.splice(levelIndex + 1);

  // Если есть дети — добавить новый select
  if (selectedOption?.childs?.length) {
    selections.value.push({
      options: selectedOption.childs,
      selectedId: "",
    });
  }
};

const labels = [
  {
    title: "Выберите область или город",
    icon: "pi pi-flag",
  },
  {
    title: "Выберите район или город",
    icon: "pi pi-building",
  },
  {
    title: "Выберите город или село",
    icon: "pi pi map-marker",
  },
];

watch(
  () => locations.value,
  (newTree) => {
    if (Array.isArray(newTree) && newTree.length > 0) {
      selections.value = [
        {
          options: newTree[0].childs,
          selectedId: "",
        },
      ];
    }
  },
  { immediate: true } // сразу при монтировании если данные уже есть
);
</script>
