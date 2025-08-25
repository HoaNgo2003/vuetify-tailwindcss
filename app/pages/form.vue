<template>
  <v-dialog max-width="1000">
    <template v-slot:activator="{ props: activatorProps }">
      <v-btn
        class="w-[150px]"
        v-bind="activatorProps"
        color="surface-variant"
        text="open"
        variant="flat"
      />
    </template>

    <template v-slot:default="{ isActive }">
      <v-card>
        <v-card-title class="d-flex justify-space-between align-center">
          <div>
            <p class="font-900 text-[25px]">Create Schedule Log</p>
          </div>

          <v-btn
            icon="mdi-close"
            variant="text"
            @click="isActive.value = false"
          />
        </v-card-title>

        <v-form ref="formRef" v-model="isFormValid">
          <div class="!p-[15px] flex flex-col gap-[15px] !text-[18px]">
            <div>
              <div class="pb-2">
                <p class="after:content-['*'] after:text-red-500">
                  Select Time And Date
                </p>
              </div>
              <v-menu
                v-model="datePicker"
                :close-on-content-click="false"
                transition="scale-transition"
                offset-y
              >
                <template v-slot:activator="{ props }">
                  <v-text-field
                    :model-value="formattedDate"
                    class="text-[20px]"
                    variant="outlined"
                    placeholder="Please Select Date"
                    readonly
                    v-bind="props"
                    :rules="[rules.required]"
                  >
                    <template v-slot:append-inner>
                      <v-icon icon="mdi-calendar" />
                    </template>
                  </v-text-field>
                </template>

                <v-date-picker
                  v-model="formData.date"
                  @update:modelValue="datePicker = false"
                />
              </v-menu>
            </div>

            <div class="flex gap-[20px]">
              <div class="flex-6 w-[100%]">
                <div class="pb-2">
                  <p class="pr-[2px] after:content-['*'] after:text-red-500">
                    Log Type
                  </p>
                </div>
                <div
                  class="grid grid-cols-2 px-[15px] py-[10px] border-1 h-[60px] items-center !pl-[10px] rounded-2xl"
                >
                  <label class="flex items-center text-[17px]">
                    <input
                      type="radio"
                      name="log_type"
                      value="Call"
                      checked
                      v-model="formData.logType"
                    />
                    <v-icon class="text-green-500 p-2" icon="mdi-phone" />
                    Call
                  </label>
                  <label class="flex items-center text-[17px]">
                    <input
                      type="radio"
                      name="log_type"
                      value="Visit"
                      v-model="formData.logType"
                    />
                    <v-icon
                      class="text-green-500 p-2"
                      icon="mdi-calendar-cursor-outline"
                    />
                    Visit
                  </label>
                </div>
              </div>

              <div class="flex-4">
                <div class="pb-2">
                  <p class="">Attach Survey Form</p>
                </div>
                <div
                  class="px-[15px] py-[10px] border-1 h-[60px] items-center !pl-[10px] rounded-2xl"
                >
                  <v-checkbox v-model="formData.survey" label="Survey Form" />
                </div>
              </div>
            </div>

            <div>
              <div class="pt-3">
                <p>Description</p>
                <v-text-field
                  v-model="formData.description"
                  class="rounded-2xl"
                  variant="outlined"
                  placeholder="Input Description"
                  :rules="[rules.required]"
                />
              </div>
            </div>
          </div>

          <v-card-actions>
            <v-spacer />
            <v-btn
              height="50px"
              rounded="lg"
              class="w-[120px] !p-[18px] border rounded-1xl font-700"
              text="Cancel"
              @click="isActive.value = false"
            />
            <v-btn
              height="50px"
              class="w-[200px] bg-black text-white rounded-lg hover:bg-gray-800"
              text="Save"
              @click="handleSave(isActive)"
            />
          </v-card-actions>
        </v-form>
      </v-card>
    </template>
  </v-dialog>
</template>

<script setup lang="ts">
import { ref } from "vue";

const isActive = ref(true);
const isFormValid = ref(false);
const formRef = ref();
const datePicker = ref(false);
const formData = ref({
  date: "",
  logType: "",
  survey: false,
  description: "",
});

const rules = {
  required: (v: any) => !!v || "This field is required",
};
const formattedDate = computed(() => {
  if (!formData.value.date) return "";
  const d = new Date(formData.value.date);
  const day = String(d.getDate()).padStart(2, "0");
  const month = String(d.getMonth() + 1).padStart(2, "0");
  const year = d.getFullYear();
  return `${day}/${month}/${year}`;
});
const handleSave = async (isActive: Ref<boolean>) => {
  const { valid } = await formRef.value.validate();
  if (valid) {
    console.log("Form data:", formData.value);
    formRef.value.reset();
  } else {
    console.warn("Validation failed");
  }
  isActive.value = false;
};
</script>
