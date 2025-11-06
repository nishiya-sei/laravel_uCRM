<script setup>
import FlashMessage from '@/Components/FlashMessage.vue';
import Pagenation from '@/Components/Pagenation.vue';
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Link } from '@inertiajs/inertia-vue3';
import { Head } from '@inertiajs/inertia-vue3';


defineProps({
    customers: Object,
});
</script>

        <template>
            <ul v-for="customer in customers.data" :key="customer.id">
                <li>{{ customer.id }}</li>
                <li>{{ customer.name }}</li>
            </ul>
            <Pagenation :links="customers.links" class="mt-6" />
        </template>

        