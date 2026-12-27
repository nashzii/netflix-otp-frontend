<script lang="ts">
	import '../app.css';
	import { onMount } from 'svelte';

	import { getFirestore, collection, query, orderBy, onSnapshot, where, Timestamp } from 'firebase/firestore';
	import { timestampToDate } from '$lib/timestampToDate';
	import app from '$lib/firebaseConfig';

	type Item = {
		device?: string;
		requester?: string;
		img?: string;
		time?: Timestamp;
		expiresAt?: Timestamp;
		link?: string;
		code?: string;
	};

	const firestore = getFirestore(app);

	let linkItems: Item[] = [];
	let codeItems: Item[] = [];
	let items: Item[] = [];

	let codeError = '';
	let copyStatus = '';
	let now = Date.now();

	$: items = [...linkItems, ...codeItems].sort(
		(a, b) => (b.time?.seconds ?? 0) - (a.time?.seconds ?? 0)
	);

	onMount(() => {
		const timer = window.setInterval(() => (now = Date.now()), 1000);
		const stopLinks = onSnapshot(query(collection(firestore, 'main'), orderBy('createAt', 'desc')),
			(snapshot) => (linkItems = snapshot.docs.map((doc) => doc.data())));
		const stopCodes = onSnapshot(
			query(collection(firestore, 'publicInlineCodes'), where('expiresAt', '>', Timestamp.now())),
			(snapshot) => {
				codeError = '';
				codeItems = snapshot.docs.map((doc) => doc.data());
			},
			() => {
				codeItems = [];
				codeError = 'ไม่สามารถโหลดรหัสยืนยันได้';
			}
		);
		return () => {
			window.clearInterval(timer);
			stopLinks();
			stopCodes();
		};
	});

	function expiresAt(item: Item) {
		return item.expiresAt?.toMillis() ?? (item.time ? item.time.toMillis() + 15 * 60 * 1000 : 0);
	}

	async function copyCode(item: Item) {
		if (!item.code || expiresAt(item) <= Date.now()) return;
		try {
			await navigator.clipboard.writeText(item.code);
			copyStatus = 'คัดลอกรหัสแล้ว';
		} catch {
			copyStatus = 'คัดลอกรหัสไม่สำเร็จ';
		}
	}
</script>

<div class="flex flex-wrap items-center gap-3 px-4 py-2">
	{#if codeError}<span role="alert">{codeError}</span>{/if}
	{#if copyStatus}<span role="status">{copyStatus}</span>{/if}
</div>

<table class="table w-full table-zebra table-pin-rows shadow-xl">
	<thead>
		<tr>
			<th class="px-4 py-2 text-left">ชื่อ</th>
			<th class="px-4 py-2 text-left">ระบบ</th>
			<th class="px-4 py-2 text-left">วันเวลา</th>
			<th class="px-4 py-2 text-left">ขอรหัส</th>
		</tr>
	</thead>
	<tbody>
		{#each items as item}
			<tr>
				<td class="px-4 py-2">
					<div class="flex items-center">
						<div class="avatar">
							<div class="w-5 h-5 rounded-lg">
								{#if item.img}
									<img src={item.img} alt="Avatar" class="rounded-lg" />
								{/if}
							</div>
						</div>
						<div class="ml-2">{item.requester ?? '—'}</div>
					</div>
				</td>
				<td class="px-4 py-2">
					{item.device}
				</td>
				<td class="px-4 py-2">
					{#if item.time}
						{timestampToDate(item.time)?.toLocaleDateString('th-TH', {
							day: '2-digit',
							month: '2-digit',
							hour: '2-digit',
							minute: '2-digit'
						})}
					{/if}
				</td>
				<td class="px-4 py-2">
					{#if expiresAt(item) <= now}
						<span class="text-red-500 font-semibold">หมดอายุ</span>
					{:else if item.code}
						<button type="button" class="text-blue-500 underline" on:click={() => copyCode(item)}>
							คัดลอกรหัส
						</button>
					{:else if item.link}
						<a href={item.link} class="text-blue-500 underline">คลิก</a>
					{/if}
				</td>
			</tr>
		{/each}
	</tbody>
</table>
