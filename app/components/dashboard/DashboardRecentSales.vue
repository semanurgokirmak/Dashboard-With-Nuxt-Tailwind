<template>
  <DashboardCard
    :title="'Recent Sales'"
    :description="'Last 7 days.'"
    :icon="'lucide:chart-column'"
  >
    <template v-if="data.length">
      <div
        v-for="(sale, index) in data"
        :key="index"
        class="relative flex items-center gap-1.5 px-2 py-2.5"
      >
        <Avatar>
          <AvatarImage
            :src="sale.user.avatar?.src"
            :alt="sale.user.name"
          />
          <AvatarFallback>
            <span class="text-lg">{{ getAvatarFallback(sale.user.name) }}</span>
          </AvatarFallback>
        </Avatar>
        <div class="flex-1 text-sm truncate">
          <p class="font-medium">
            {{ sale.user.name }}
          </p>
          <p class="text-muted-foreground">
            {{ sale.user.email }}
          </p>
        </div>

        <p class="text-lg font-medium">
          {{ formatCurrency(sale.price) }}
        </p>
      </div>
    </template>
    <template v-else>
      <div
        v-for="i in 3"
        :key="i"
        class="px-4 py-4"
      >
        <Skeleton
          class="w-full h-5 rounded-sm"
        />
      </div>
    </template>
  </DashboardCard>
</template>

<script lang="ts" setup>
import { onMounted, ref, type Ref } from 'vue'
import { sleep, getAvatarFallback, formatCurrency } from '../../utils/index'

interface Sale {
  user: {
    name: string
    email: string
    avatar: {
      src: string
    }
  }
  price: number
}

const sales = [
  {
    user: {
      name: 'Zeynep Kaya',
      email: 'zeynep.kaya@gmail.com',
      avatar: {
        src: 'https://i.pravatar.cc/128?u=30',
      },
    },
    price: 120,
  },
  {
    user: {
      name: 'Ahmet Yılmaz',
      email: 'ahmet.yilmaz@gmail.com',
      avatar: {
        src: 'https://i.pravatar.cc/128?u=38',
      },
    },
    price: 560,
  },
  {
    user: {
      name: 'Mehmet Özkan',
      email: 'mehmet.ozkan@outlook.com',
      avatar: {
        src: 'https://i.pravatar.cc/128?u=35',
      },
    },
    price: 350,
  },
  {
    user: {
      name: 'Ayşe Demir',
      email: 'ayse.demir@gmail.com',
      avatar: {
        src: 'https://i.pravatar.cc/128?u=56',
      },
    },
    price: 80,
  },
  {
    user: {
      name: 'Can Arslan',
      email: 'can.arslan@yandex.com',
      avatar: {
        src: 'https://i.pravatar.cc/128?u=77',
      },
    },
    price: 350,
  },
  {
    user: {
      name: 'Elif Şahin',
      email: 'elif.sahin@gmail.com',
      avatar: {
        src: 'https://i.pravatar.cc/128?u=73',
      },
    },
    price: 80,
  },
]

const data = ref<Sale[]>([])

const execute = async () => {
  await sleep(500)
  data.value = sales
}

onMounted(() => {
  execute()
})
</script>
