<template>
	<ion-page>
		<ion-header>
			<ion-toolbar>
				<ion-buttons>
					<ion-button id="open-modal-to-setting" @click="setOpenSetting(true)">設置</ion-button>
					<ion-input @click="refShowHistory = true" placeholder="website url" v-model="refWebsite"></ion-input>
					<ion-button @click="visitWebsite">GO</ion-button>
				</ion-buttons>
			</ion-toolbar>

			<ion-popover :is-open="refShowHistory" @didDismiss="refShowHistory = false" trigger-action="click">
				<ion-content>
					<ion-list>
					<ion-item
						button
						v-for="item in refHistory"
						:key="item"
						@click="selectHistory(item)">
						<ion-label>{{ item }}</ion-label>
					</ion-item>
					</ion-list>
				</ion-content>
			</ion-popover>

		</ion-header>
		<ion-content :fullscreen="true">
			<ion-header collapse="condense">
				<ion-toolbar>
					<ion-title size="large">Tab 1</ion-title>
				</ion-toolbar>
			</ion-header>
			<div>{{ refDebugMsg }}</div>
			<div>
				<div ref="refReader" v-html="refCleanHtmlContent" @click="handleContentClick">
				</div>
			</div>
			<ion-modal :is-open="isOpenSetting" @didDismiss="setOpenSetting(false)" :style="{ height: '50%'}">
				<ion-list>
					<ion-item><ion-input label="前景：" type="color" value="#ffffff" v-model="refCommonStyle.color"></ion-input></ion-item>
					<ion-item><ion-input label="後景：" type="color" value="#000000" v-model="refCommonStyle.backgroundColor"></ion-input></ion-item>
					<ion-item>
							<ion-select label="字體："
								@ionChange="onFontChange($event)"
								:style="{ fontFamily: refCommonStyle.fontFamily }"
								v-model="refCommonStyle.fontFamily">
								<ion-select-option
									v-for="(item, index) in fontFamilies" :key="index" :value="item">
									{{ item }}
								</ion-select-option>
							</ion-select>
						</ion-item>
						<ion-item>
							<ion-range label="大小：" type="range" min="5" max="60" step="1" value="16" v-model.number="fontSizeComputed"></ion-range>
						</ion-item>
						<ion-item>
							<ion-range label="屏寬：" type="range" min="1" max="100" step="1" value="100" v-model.number="pWidthComputed"></ion-range>
						</ion-item>
						<ion-item>
							<ion-button @click="setOpenSetting(false)">關閉</ion-button>
						</ion-item>
				</ion-list>
			</ion-modal>
		</ion-content>
	</ion-page>
</template>



<script setup lang="ts">
import { IonPage, IonHeader, IonToolbar, IonTitle, IonContent, IonInput, IonButton, IonButtons, IonLabel, IonModal, IonList, IonSelect, IonSelectOption, IonItem, IonPopover, IonText, IonRange, onIonViewWillLeave } from '@ionic/vue';
import { ref, computed, reactive, watch } from 'vue';
//https://github.com/capacitor-community/http
//import { Http } from '@capacitor-community/http';
import { CapacitorHttp, HttpResponse } from '@capacitor/core';


let HEADERS='User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:150.0) Gecko/20100101 Firefox/150.0'

const refDebugMsg = ref('debug');

const refHistory = reactive(['history']);
const refShowHistory = ref(false);
//const setShowHistory = (state) => { refShowHistory.value = state; };


const refCleanHtmlContent = ref('test');
const refWebsite = ref('');
const refSiteDomain = ref('domain');

const refReader = ref();
//const refSettingModal = ref();



const fontFamilies = reactive(['CREATXR_BLACK_MONO_STRETCH', 'sans-serif','sans-serif-thin','sans-serif-light','sans-serif-medium','sans-serif-black','arial','helvetica','tahoma','verdana','sans-serif-condensed','sans-serif-condensed-light','sans-serif-condensed-medium','serif','serif-bold','times','times new roman','palatino','georgia','baskerville','goudy','fantasy','ITC Stone Serif','monospace','sans-serif-monospace','monaco','serif-monospace','courier','courier new','casual','cursive','sans-serif-smallcaps','source-sans-pro','source-sans-pro-semi-bold','roboto-flex']);


const isOpenSetting = ref(false);
const setOpenSetting = (state) => { isOpenSetting.value = state; };

onIonViewWillLeave(async() => {
	isOpenSetting.value = false;
	//refSettingModal.value?.$el.dismiss();
});


const selectHistory = (val) => {
	refWebsite.value = val;
	refShowHistory.value = false;
};


const saveHistory = (url) => {
	refHistory.push(url);
	if(refHistory.length > 5) refHistory.shift();
};


const handleContentClick = (event) => {
	const target = event.target.closest('a'); // 尋找被點擊的連結

	if (target) {
		event.preventDefault(); // 攔截默認跳轉動作
		let url = target.getAttribute('data-original-url') || target.href;
//		console.log('data-original-url: ', target.getAttribute('data-original-url'));
//		console.log('href: ', target.href);
		refDebugMsg.value = url;
		console.log("攔截到點擊，準備處理新 URL:", url);

		if(url.match(/^https?\:\/\/localhost/) !== null) {
			let newUrl = `${refSiteDomain.value}${url.replace(/^https?\:\/\/localhost(?:\:\d+)?/, '')}`;
			refDebugMsg.value += newUrl;
			url = newUrl;
		}

		doGet(url);
		saveHistory(url);
	}
};


const fontSizeComputed = computed({
	get: () => { return parseInt(refCommonStyle.fontSize) || 0 },
	set: (val) => {
		refCommonStyle.fontSize = val + 'px'
	}
});


const refCommonStyle = reactive({
		color: '#ffffff',
		backgroundColor: '#000000',
//		whiteSpace: 'normal',
//		display: 'flex',
//		textWrap: 'wrap',
		overflow: 'hidden',
		fontSize: '16px',
		fontFamily: 'CREATXR_BLACK_MONO_STRETCH',
		display: 'grid',
		gridTemplateColumns: 'repeat(auto-fit, auto-fit)'
	});


//
//Object.defineProperty(refCommonStyle, 'fontSize', {
//	get() {
//		return this._fontSize + 'px'; // 讀取時：返回 "16px"
//	},
//	set(val) {
//		this._fontSize = parseInt(val) || 0; // 寫入時：只存數字
//	},
//	enumerable: true,
//	configurable: true
//});
//refCommonStyle.fontSize = 16;


const refPre = ref();

watch([refCommonStyle], async(newVal, oldVal) => {
	const el = refReader?.value?.querySelector('div,pre[role=readerContent]');
	console.log(el);
	if(el !== null && el !== undefined) {
		el.style = '';
		Object.assign(el.style, refCommonStyle);
	}
}, { deep: true, immediate: true });



const onFontChange = (ev) => {
	const newValue = ev.detail.value;
	console.log('手動賦值新字體:', newValue);
	refCommonStyle.fontFamily = newValue;
};


const styleJsonToString = (styleJson) => {
		return Object.entries(styleJson)
			.map(([k, v]) => `${k.replace(/[A-Z]/g, m => "-" + m.toLowerCase())}:${v}`)
			.join('; ');
	};


const doGet = async (url) => {
	//console.log(url);
	//console.log(url.match(/https?\:\/\/([^\.\/]+\.)?[^\.\/]+\.[^\.\/]+/));
	refSiteDomain.value = url.match(/https?\:\/\/(?:[^\.\/]+\.)?[^\.\/]+\.[^\.\/]+(?:\:\d+)?/)?.[0];

	const options = {
		url: url,
		headers: { 'User-Agent': 'Mozilla/5.0 (X11; Linux x86_64; rv:150.0) Gecko/20100101 Firefox/150.0' }
//		params: { size: 'XL' },
	};

	//const response: HttpResponse = await Http.get(options);
	const response: HttpResponse = await CapacitorHttp.get(options);
	const rawHtml = await response.data;
	const parser = new DOMParser();
	const doc = parser.parseFromString(rawHtml, 'text/html');

	doc.querySelectorAll('script, style, iframe').forEach(el => el.remove());
	doc.querySelectorAll('[style*="z-index"]').forEach(el => el.remove());
	doc.querySelectorAll('*').forEach(el => {
		if(el.tagName === 'A') {
//			console.log(el);
//			console.log(el.href);
//			console.log(el.getAttribute('href'));
			const hrefAttr = el.getAttribute('href'); //此處不可以使用 el.href 因爲這會把相對路徑轉成絕對路徑，下一行的判斷永遠不會觸發。
			if(hrefAttr.match(/^http/) === null) {
				if(hrefAttr.match(/^\//) === null) { //todo
					el.setAttribute('href', `${url.replace(/\/?[^\/]+$/,'/')}${el.getAttribute('href')}`);
				} else {
					//console.log('url.match: ', url.match(/https?\:\/\/(?:[^\.\/]+\.)?[^\.\/]+\.[^\.\/]+(?:\:\d+)?/)?.[0]);
					el.setAttribute('href', `${url.match(/https?\:\/\/(?:[^\.\/]+\.)?[^\.\/]+\.[^\.\/]+(?:\:\d+)?/)?.[0]}${el.getAttribute('href')}`);

					//另一種寫法
					//使用 (?<=\:\/\/[^\/]{0,50})\/.* 以獲取「根」，卽 https://xxx.yyy.zzz:1234/ 的第三個 / 開始的部份
					//此處，反向肯定預查中可用如 {0,50} 但不可用 * 或 +
				}
			}
//			console.log(el);
		}
//
//		if(el.tagName === 'P') {
//			el.outerHTML = el.innerText + '\n';
//		}


		el.getAttributeNames().forEach(attr => {
				//console.log(attr);
				if(attr.toLowerCase() === 'href') return;
				if(attr.toLowerCase() === 'data-original-url') return;
				el.removeAttribute(attr);
			});
	});
	//看著倒是用 div 容易處理。
	const elPre = document.createElement('div');
	//elPre.ref = refPre; //不可行
	//elPre.id = 'reader'; //會重復
	elPre.role = 'readerContent';
	//elPre.style = styleJsonToString(refCommonStyle); //不可行
	Object.assign(elPre.style, refCommonStyle);
	//elPre.classList.add('common');
	elPre.innerHTML = doc.body.innerHTML;
//
////
//	elPre.innerHTML = elPre.innerHTML //用 div 就沒必要
//		.replace(/([^A-Za-z\"\'\<\>]+)\s+([^A-Za-z\"\'\<\>]+)/g, '$1$2 ')
//		.replace(/\s+/g, ' ')
////		.replace(/<p>/g, '\n')
////		.replace(/<\/p>/g, '\n') //用 div 就沒必要
//		.replace(/<br>/g, '\n') //用 div 就沒必要
//		.replace(/[\n][ \r\n]+/g, '\n\n');
//
//
	doc.body.innerHTML = elPre.outerHTML;
//	console.log(doc);
	const cleanBody = doc.body.innerHTML;
	refCleanHtmlContent.value = cleanBody;
	refReader.value?.scrollIntoView();

	//console.log(`%c 過濾後的純淨 HTML：`, 'background: #222; color: #ff0000; font-size: 12px; padding: 2px 4px;', "", cleanBody);
	//console.log(`%c 過濾後的純淨 HTML：`, 'background: #222; color: #ff0000; font-size: 12px; padding: 2px 4px;');

	// or...
	// const response = await Http.request({ ...options, method: 'GET' })
};



const visitWebsite = (e) => {
		doGet(refWebsite.value);
		saveHistory(refWebsite.value);
	};


const refWidth = ref(80);

const pWidthComputed = computed({
	get: () => {
		return refWidth.value;
		},
	set: (val) => {
		refWidth.value = val;
		//const el = refReader?.value?.querySelector('div,pre[role=readerContent]');
		//document.documentElement.style.setProperty('--p-width', `${refWidth.value}%`);
		refReader?.value.style.setProperty('--p-width', `${refWidth.value}%`);
	}
});

</script>


<style>
:root {
	--p-width: 85%;
}


p {
	width: var(--p-width);
}


@font-face {
	font-family: 'CREATXR_BLACK_MONO_STRETCH';
	src: url('/fonts/CREATXR_BLACK_MONO_STRETCH.ttf');
}
</style>
