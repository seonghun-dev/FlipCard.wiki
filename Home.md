
<html><head><meta http-equiv="Content-Type" content="text/html; charset=utf-8"/><title>분산 시스템 TEAM PROJECT</title><style>
/* webkit printing magic: print all background colors */
html {
	-webkit-print-color-adjust: exact;
}
* {
	box-sizing: border-box;
	-webkit-print-color-adjust: exact;
}

html,
body {
	margin: 0;
	padding: 0;
}
@media only screen {
	body {
		margin: 2em auto;
		max-width: 900px;
		color: rgb(55, 53, 47);
	}
}

body {
	line-height: 1.5;
	white-space: pre-wrap;
}

a,
a.visited {
	color: inherit;
	text-decoration: underline;
}

.pdf-relative-link-path {
	font-size: 80%;
	color: #444;
}

h1,
h2,
h3 {
	letter-spacing: -0.01em;
	line-height: 1.2;
	font-weight: 600;
	margin-bottom: 0;
}

.page-title {
	font-size: 2.5rem;
	font-weight: 700;
	margin-top: 0;
	margin-bottom: 0.75em;
}

h1 {
	font-size: 1.875rem;
	margin-top: 1.875rem;
}

h2 {
	font-size: 1.5rem;
	margin-top: 1.5rem;
}

h3 {
	font-size: 1.25rem;
	margin-top: 1.25rem;
}

.source {
	border: 1px solid #ddd;
	border-radius: 3px;
	padding: 1.5em;
	word-break: break-all;
}

.callout {
	border-radius: 3px;
	padding: 1rem;
}

figure {
	margin: 1.25em 0;
	page-break-inside: avoid;
}

figcaption {
	opacity: 0.5;
	font-size: 85%;
	margin-top: 0.5em;
}

mark {
	background-color: transparent;
}

.indented {
	padding-left: 1.5em;
}

hr {
	background: transparent;
	display: block;
	width: 100%;
	height: 1px;
	visibility: visible;
	border: none;
	border-bottom: 1px solid rgba(55, 53, 47, 0.09);
}

img {
	max-width: 100%;
}

@media only print {
	img {
		max-height: 100vh;
		object-fit: contain;
	}
}

@page {
	margin: 1in;
}

.collection-content {
	font-size: 0.875rem;
}

.column-list {
	display: flex;
	justify-content: space-between;
}

.column {
	padding: 0 1em;
}

.column:first-child {
	padding-left: 0;
}

.column:last-child {
	padding-right: 0;
}

.table_of_contents-item {
	display: block;
	font-size: 0.875rem;
	line-height: 1.3;
	padding: 0.125rem;
}

.table_of_contents-indent-1 {
	margin-left: 1.5rem;
}

.table_of_contents-indent-2 {
	margin-left: 3rem;
}

.table_of_contents-indent-3 {
	margin-left: 4.5rem;
}

.table_of_contents-link {
	text-decoration: none;
	opacity: 0.7;
	border-bottom: 1px solid rgba(55, 53, 47, 0.18);
}

table,
th,
td {
	border: 1px solid rgba(55, 53, 47, 0.09);
	border-collapse: collapse;
}

table {
	border-left: none;
	border-right: none;
}

th,
td {
	font-weight: normal;
	padding: 0.25em 0.5em;
	line-height: 1.5;
	min-height: 1.5em;
	text-align: left;
}

th {
	color: rgba(55, 53, 47, 0.6);
}

ol,
ul {
	margin: 0;
	margin-block-start: 0.6em;
	margin-block-end: 0.6em;
}

li > ol:first-child,
li > ul:first-child {
	margin-block-start: 0.6em;
}

ul > li {
	list-style: disc;
}

ul.to-do-list {
	text-indent: -1.7em;
}

ul.to-do-list > li {
	list-style: none;
}

.to-do-children-checked {
	text-decoration: line-through;
	opacity: 0.375;
}

ul.toggle > li {
	list-style: none;
}

ul {
	padding-inline-start: 1.7em;
}

ul > li {
	padding-left: 0.1em;
}

ol {
	padding-inline-start: 1.6em;
}

ol > li {
	padding-left: 0.2em;
}

.mono ol {
	padding-inline-start: 2em;
}

.mono ol > li {
	text-indent: -0.4em;
}

.toggle {
	padding-inline-start: 0em;
	list-style-type: none;
}

/* Indent toggle children */
.toggle > li > details {
	padding-left: 1.7em;
}

.toggle > li > details > summary {
	margin-left: -1.1em;
}

.selected-value {
	display: inline-block;
	padding: 0 0.5em;
	background: rgba(206, 205, 202, 0.5);
	border-radius: 3px;
	margin-right: 0.5em;
	margin-top: 0.3em;
	margin-bottom: 0.3em;
	white-space: nowrap;
}

.collection-title {
	display: inline-block;
	margin-right: 1em;
}

time {
	opacity: 0.5;
}

.icon {
	display: inline-block;
	max-width: 1.2em;
	max-height: 1.2em;
	text-decoration: none;
	vertical-align: text-bottom;
	margin-right: 0.5em;
}

img.icon {
	border-radius: 3px;
}

.user-icon {
	width: 1.5em;
	height: 1.5em;
	border-radius: 100%;
	margin-right: 0.5rem;
}

.user-icon-inner {
	font-size: 0.8em;
}

.text-icon {
	border: 1px solid #000;
	text-align: center;
}

.page-cover-image {
	display: block;
	object-fit: cover;
	width: 100%;
	height: 30vh;
}

.page-header-icon {
	font-size: 3rem;
	margin-bottom: 1rem;
}

.page-header-icon-with-cover {
	margin-top: -0.72em;
	margin-left: 0.07em;
}

.page-header-icon img {
	border-radius: 3px;
}

.link-to-page {
	margin: 1em 0;
	padding: 0;
	border: none;
	font-weight: 500;
}

p > .user {
	opacity: 0.5;
}

td > .user,
td > time {
	white-space: nowrap;
}

input[type="checkbox"] {
	transform: scale(1.5);
	margin-right: 0.6em;
	vertical-align: middle;
}

p {
	margin-top: 0.5em;
	margin-bottom: 0.5em;
}

.image {
	border: none;
	margin: 1.5em 0;
	padding: 0;
	border-radius: 0;
	text-align: center;
}

.code,
code {
	background: rgba(135, 131, 120, 0.15);
	border-radius: 3px;
	padding: 0.2em 0.4em;
	border-radius: 3px;
	font-size: 85%;
	tab-size: 2;
}

code {
	color: #eb5757;
}

.code {
	padding: 1.5em 1em;
}

.code-wrap {
	white-space: pre-wrap;
	word-break: break-all;
}

.code > code {
	background: none;
	padding: 0;
	font-size: 100%;
	color: inherit;
}

blockquote {
	font-size: 1.25em;
	margin: 1em 0;
	padding-left: 1em;
	border-left: 3px solid rgb(55, 53, 47);
}

.bookmark {
	text-decoration: none;
	max-height: 8em;
	padding: 0;
	display: flex;
	width: 100%;
	align-items: stretch;
}

.bookmark-title {
	font-size: 0.85em;
	overflow: hidden;
	text-overflow: ellipsis;
	height: 1.75em;
	white-space: nowrap;
}

.bookmark-text {
	display: flex;
	flex-direction: column;
}

.bookmark-info {
	flex: 4 1 180px;
	padding: 12px 14px 14px;
	display: flex;
	flex-direction: column;
	justify-content: space-between;
}

.bookmark-image {
	width: 33%;
	flex: 1 1 180px;
	display: block;
	position: relative;
	object-fit: cover;
	border-radius: 1px;
}

.bookmark-description {
	color: rgba(55, 53, 47, 0.6);
	font-size: 0.75em;
	overflow: hidden;
	max-height: 4.5em;
	word-break: break-word;
}

.bookmark-href {
	font-size: 0.75em;
	margin-top: 0.25em;
}

.sans { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, "Apple Color Emoji", Arial, sans-serif, "Segoe UI Emoji", "Segoe UI Symbol"; }
.code { font-family: "SFMono-Regular", Consolas, "Liberation Mono", Menlo, Courier, monospace; }
.serif { font-family: Lyon-Text, Georgia, YuMincho, "Yu Mincho", "Hiragino Mincho ProN", "Hiragino Mincho Pro", "Songti TC", "Songti SC", "SimSun", "Nanum Myeongjo", NanumMyeongjo, Batang, serif; }
.mono { font-family: iawriter-mono, Nitti, Menlo, Courier, monospace; }
.pdf .sans { font-family: Inter, -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, "Apple Color Emoji", Arial, sans-serif, "Segoe UI Emoji", "Segoe UI Symbol", 'Twemoji', 'Noto Color Emoji', 'Noto Sans CJK SC', 'Noto Sans CJK KR'; }

.pdf .code { font-family: Source Code Pro, "SFMono-Regular", Consolas, "Liberation Mono", Menlo, Courier, monospace, 'Twemoji', 'Noto Color Emoji', 'Noto Sans Mono CJK SC', 'Noto Sans Mono CJK KR'; }

.pdf .serif { font-family: PT Serif, Lyon-Text, Georgia, YuMincho, "Yu Mincho", "Hiragino Mincho ProN", "Hiragino Mincho Pro", "Songti TC", "Songti SC", "SimSun", "Nanum Myeongjo", NanumMyeongjo, Batang, serif, 'Twemoji', 'Noto Color Emoji', 'Noto Sans CJK SC', 'Noto Sans CJK KR'; }

.pdf .mono { font-family: PT Mono, iawriter-mono, Nitti, Menlo, Courier, monospace, 'Twemoji', 'Noto Color Emoji', 'Noto Sans Mono CJK SC', 'Noto Sans Mono CJK KR'; }

.highlight-default {
}
.highlight-gray {
	color: rgb(155,154,151);
}
.highlight-brown {
	color: rgb(100,71,58);
}
.highlight-orange {
	color: rgb(217,115,13);
}
.highlight-yellow {
	color: rgb(223,171,1);
}
.highlight-teal {
	color: rgb(15,123,108);
}
.highlight-blue {
	color: rgb(11,110,153);
}
.highlight-purple {
	color: rgb(105,64,165);
}
.highlight-pink {
	color: rgb(173,26,114);
}
.highlight-red {
	color: rgb(224,62,62);
}
.highlight-gray_background {
	background: rgb(235,236,237);
}
.highlight-brown_background {
	background: rgb(233,229,227);
}
.highlight-orange_background {
	background: rgb(250,235,221);
}
.highlight-yellow_background {
	background: rgb(251,243,219);
}
.highlight-teal_background {
	background: rgb(221,237,234);
}
.highlight-blue_background {
	background: rgb(221,235,241);
}
.highlight-purple_background {
	background: rgb(234,228,242);
}
.highlight-pink_background {
	background: rgb(244,223,235);
}
.highlight-red_background {
	background: rgb(251,228,228);
}
.block-color-default {
	color: inherit;
	fill: inherit;
}
.block-color-gray {
	color: rgba(55, 53, 47, 0.6);
	fill: rgba(55, 53, 47, 0.6);
}
.block-color-brown {
	color: rgb(100,71,58);
	fill: rgb(100,71,58);
}
.block-color-orange {
	color: rgb(217,115,13);
	fill: rgb(217,115,13);
}
.block-color-yellow {
	color: rgb(223,171,1);
	fill: rgb(223,171,1);
}
.block-color-teal {
	color: rgb(15,123,108);
	fill: rgb(15,123,108);
}
.block-color-blue {
	color: rgb(11,110,153);
	fill: rgb(11,110,153);
}
.block-color-purple {
	color: rgb(105,64,165);
	fill: rgb(105,64,165);
}
.block-color-pink {
	color: rgb(173,26,114);
	fill: rgb(173,26,114);
}
.block-color-red {
	color: rgb(224,62,62);
	fill: rgb(224,62,62);
}
.block-color-gray_background {
	background: rgb(235,236,237);
}
.block-color-brown_background {
	background: rgb(233,229,227);
}
.block-color-orange_background {
	background: rgb(250,235,221);
}
.block-color-yellow_background {
	background: rgb(251,243,219);
}
.block-color-teal_background {
	background: rgb(221,237,234);
}
.block-color-blue_background {
	background: rgb(221,235,241);
}
.block-color-purple_background {
	background: rgb(234,228,242);
}
.block-color-pink_background {
	background: rgb(244,223,235);
}
.block-color-red_background {
	background: rgb(251,228,228);
}
.select-value-color-default { background-color: rgba(206,205,202,0.5); }
.select-value-color-gray { background-color: rgba(155,154,151, 0.4); }
.select-value-color-brown { background-color: rgba(140,46,0,0.2); }
.select-value-color-orange { background-color: rgba(245,93,0,0.2); }
.select-value-color-yellow { background-color: rgba(233,168,0,0.2); }
.select-value-color-green { background-color: rgba(0,135,107,0.2); }
.select-value-color-blue { background-color: rgba(0,120,223,0.2); }
.select-value-color-purple { background-color: rgba(103,36,222,0.2); }
.select-value-color-pink { background-color: rgba(221,0,129,0.2); }
.select-value-color-red { background-color: rgba(255,0,26,0.2); }

.checkbox {
	display: inline-flex;
	vertical-align: text-bottom;
	width: 16;
	height: 16;
	background-size: 16px;
	margin-left: 2px;
	margin-right: 5px;
}

.checkbox-on {
	background-image: url("data:image/svg+xml;charset=UTF-8,%3Csvg%20width%3D%2216%22%20height%3D%2216%22%20viewBox%3D%220%200%2016%2016%22%20fill%3D%22none%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%0A%3Crect%20width%3D%2216%22%20height%3D%2216%22%20fill%3D%22%2358A9D7%22%2F%3E%0A%3Cpath%20d%3D%22M6.71429%2012.2852L14%204.9995L12.7143%203.71436L6.71429%209.71378L3.28571%206.2831L2%207.57092L6.71429%2012.2852Z%22%20fill%3D%22white%22%2F%3E%0A%3C%2Fsvg%3E");
}

.checkbox-off {
	background-image: url("data:image/svg+xml;charset=UTF-8,%3Csvg%20width%3D%2216%22%20height%3D%2216%22%20viewBox%3D%220%200%2016%2016%22%20fill%3D%22none%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%0A%3Crect%20x%3D%220.75%22%20y%3D%220.75%22%20width%3D%2214.5%22%20height%3D%2214.5%22%20fill%3D%22white%22%20stroke%3D%22%2336352F%22%20stroke-width%3D%221.5%22%2F%3E%0A%3C%2Fsvg%3E");
}
	
</style></head><body><article id="01cdb592-a14f-4047-b55b-b133f46fbdb9" class="page sans"><header><h1 class="page-title">분산 시스템 TEAM PROJECT</h1></header><div class="page-body"><figure class="block-color-gray_background callout" style="white-space:pre-wrap;display:flex" id="4427a63f-09e9-4228-b09f-e93645033eb6"><div style="font-size:1.5em"><span class="icon">📌</span></div><div style="width:100%"><strong>애플리케이션 최소 기능</strong>

1) 여러 개의 클라이언트가 서버로 로그인 및 로그아웃 기능

2) 클라이언트에게 다른 클라이언트의 로그인/로그아웃 상태 알림 기능

3) 클라이언트들이 서로 메시지나 콘텐츠 공유를 통해 상호작용하는 기능</div></figure><p id="9fe8ecb2-31f6-4364-b0fc-6dc276f36576" class="">
</p><h2 id="da4f16f4-1bda-4c1e-b1c0-a3651c0a242f" class="">CM 활용 프로젝트 자료조사(레퍼런스)</h2><p id="c7569286-51ca-4081-ba15-42a0e8b825b1" class="">
</p><h2 id="5afd0345-6459-4003-b5ca-068fbede114e" class="block-color-blue_background"> DodamDodam</h2><figure class="block-color-gray_background callout" style="white-space:pre-wrap;display:flex" id="78129282-cd27-4fc3-b1e5-aedf388c3b81"><div style="font-size:1.5em"><span class="icon">💡</span></div><div style="width:100%">멀티 유저의 학습을 도와주는 타이머 어플</div></figure><h3 id="347e4b7e-7053-4a5d-837b-8816f54824fd" class="">👉코드</h3><p id="a223c5a1-ab56-4c00-be68-f272e0a82de9" class=""><a href="https://github.com/enurinm/DodamDodam">https://github.com/enurinm/DodamDodam</a></p><h3 id="eab10437-ae46-4ea3-9931-8ec50c1e5bbe" class="">시연영상</h3><p id="960e2c31-7273-4b7c-bbe0-fabe850ee66e" class=""><a href="https://www.youtube.com/playlist?list=PLIQFkNPFMKK2KIjrLJWWWIqrUvgE7Z-T8">https://www.youtube.com/playlist?list=PLIQFkNPFMKK2KIjrLJWWWIqrUvgE7Z-T8</a></p><p id="394f33ea-0df6-414f-acb7-d1c57907c089" class="">
</p><hr id="89aeec4a-08a2-4eb5-a239-eadf8d531080"/><h3 id="25457102-0280-4183-9c41-ebfc1e1ba1c3" class="block-color-blue_background">릴레이소설</h3><figure class="block-color-gray_background callout" style="white-space:pre-wrap;display:flex" id="13748504-f697-4c67-ac71-64df1c50b3b7"><div style="font-size:1.5em"><span class="icon">💡</span></div><div style="width:100%">CM 라이브러리를 활용한 릴레이소설</div></figure><h3 id="1e39c199-8e10-431e-a5eb-9980cf965db2" class="">👉코드</h3><p id="3f91a1ad-05fd-4ef8-b815-248cc77dc35a" class=""><a href="https://github.com/uyttyu7532/RelayNovel">https://github.com/uyttyu7532/RelayNovel</a></p><h3 id="4d1ab945-fb05-4d64-8c94-27e4910fad66" class="">시연영상</h3><p id="e4e52bc0-a192-4617-a332-d009c1f18925" class=""><a href="https://www.youtube.com/watch?v=gW14U042-iQ">https://www.youtube.com/watch?v=gW14U042-iQ</a></p><p id="4451fbca-6409-4ffa-bacb-cc4d5412a6a7" class="">
</p><hr id="9c007afd-9e55-4792-85a8-e83b9f00be26"/><h3 id="c202f104-c943-4d46-87ab-167486c6f001" class="block-color-blue_background">분산시스템 매칭 어플</h3><figure class="block-color-gray_background callout" style="white-space:pre-wrap;display:flex" id="b95ad0b5-a3f2-4f91-ba8a-95d178ea1cf1"><div style="font-size:1.5em"><span class="icon">💡</span></div><div style="width:100%">CM 라이브러리를 활용한 분산시스템 매칭어플</div></figure><h3 id="54b6aaa8-02c1-4db7-b271-e13c51455cae" class="">👉 코드</h3><p id="aa47a55c-a64f-473c-92bb-b9c641ecbeab" class=""><a href="https://github.com/hona-g/DS-Matching-App">https://github.com/hona-g/DS-Matching-App</a></p><p id="40c0aec0-9fd5-443a-9a5b-9375298f6c84" class="">
</p><hr id="f0e6f1f6-862c-4379-85c3-2f5f3ab376bc"/><h3 id="02ea0574-fe10-4e40-ae6a-82b94271bc9b" class="block-color-blue_background">릴레이 드로잉</h3><figure class="block-color-gray_background callout" style="white-space:pre-wrap;display:flex" id="6bb5f663-39d3-4e92-9cfd-dbb650e95525"><div style="font-size:1.5em"><span class="icon">💡</span></div><div style="width:100%">CM 라이브러리를 활용한 릴레이 드로잉</div></figure><h3 id="667f8c14-e9da-44ae-a2ac-51a2cb21fd1c" class="">시연영상</h3><p id="59df09d7-ba95-430d-ab22-53c7745cef67" class=""><a href="https://youtu.be/1MYjWOdtmc0">https://youtu.be/1MYjWOdtmc0</a></p><p id="ba4f557c-ee22-46b4-9071-cd51527fd302" class="">
</p><hr id="a73dcd1c-549d-47ab-ab7e-47eb2c5d021e"/><h3 id="2919b22a-529b-4e70-bd25-ecba35472e8a" class="block-color-blue_background">KEY CAFE</h3><figure class="block-color-gray_background callout" style="white-space:pre-wrap;display:flex" id="bcd3345d-1587-431d-bc86-808986e703b1"><div style="font-size:1.5em"><span class="icon">💡</span></div><div style="width:100%">Simple, lightweight, distributed in-memory key-value store written in java using CM and netty</div></figure><h3 id="39d80493-28e6-46ad-a136-71d11e5aebb3" class="">👉 코드</h3><p id="e9404c32-25e0-4865-9ea9-43cf89ac1c75" class=""><a href="https://github.com/actumn/keycafe">https://github.com/actumn/keycafe</a></p><p id="cd7e0d4b-739b-4b29-a1f3-538afb159488" class="">
</p><hr id="550cf644-3f3c-46af-b263-aecdcfe6b25c"/><h3 id="7cdc0bdc-eac4-4ffc-96bb-7d8a8b61b221" class="block-color-blue_background">CM ATTACK</h3><figure class="block-color-gray_background callout" style="white-space:pre-wrap;display:flex" id="ce523647-af65-40cb-8979-67935a861211"><div style="font-size:1.5em"><span class="icon">💡</span></div><div style="width:100%">실시간 1대 1 온라인 FPS 게임</div></figure><h3 id="f4a03b03-34af-4725-acaf-34b2f330e72e" class="">👉 코드</h3><p id="dda8627a-d153-41b8-9e7d-ebda4a9791c1" class=""><a href="https://github.com/cacao518/CM_Attack">https://github.com/cacao518/CM_Attack</a></p><h3 id="42fb9b22-3afb-4330-9563-662465eb1575" class="">시연영상</h3><p id="7d4165b8-3b6c-4a6d-bdbb-72840c77b22f" class=""><a href="https://www.youtube.com/watch?v=NT5deyIGM_M">https://www.youtube.com/watch?v=NT5deyIGM_M</a></p><p id="b071d455-fd0d-4089-9552-02bb07810817" class="">
</p><hr id="e63ee158-299b-4ba1-93cb-7c2d85b95e3a"/><h3 id="6fa8b2b4-678d-414b-94f3-f0daea9c8471" class="block-color-blue_background">CMind</h3><figure class="block-color-gray_background callout" style="white-space:pre-wrap;display:flex" id="24442ff3-9d1b-41e9-877b-0ad041a9c2e4"><div style="font-size:1.5em"><span class="icon">💡</span></div><div style="width:100%">Java 기반 캐치마인드</div></figure><h3 id="87580f63-c483-46c8-b799-e18b8196978f" class="">👉 코드</h3><p id="a710f017-f36f-4813-be33-4f74de854dd7" class=""><a href="https://github.com/jeongopo/CMind">https://github.com/jeongopo/CMind</a></p><p id="902fb79c-95dc-4b30-8d7b-2869414edc65" class="">
</p><hr id="ed90c4ff-97a3-4ca2-8d52-57493921a649"/><h3 id="63535f61-e1f5-4bb2-94da-08a97e625f69" class="block-color-blue_background">CM-Framework</h3><figure class="block-color-gray_background callout" style="white-space:pre-wrap;display:flex" id="aa05707e-fd16-4fdc-be29-f1899cb8a858"><div style="font-size:1.5em"><span class="icon">💡</span></div><div style="width:100%">There is a Framework named &#x27;CM&#x27;, Our team improved the security problem especially Login function.</div></figure><h3 id="14423d12-d0ce-4474-92fb-002c45ad8814" class="">👉 코드</h3><p id="24c7bf74-4bfc-42ba-999b-0d3ee5483ba2" class=""><a href="https://github.com/milkcoke/CM-Framework">https://github.com/milkcoke/CM-Framework</a></p><p id="829dbfdd-5d4b-4d3b-b394-60500f006e09" class="">
</p><hr id="4e94ebb0-5cf3-4e2b-96da-a4511dcd8d4c"/><h3 id="ae08c58b-a674-4ae1-baa3-12003a684c81" class="block-color-blue_background">Photo-Diary</h3><figure class="block-color-gray_background callout" style="white-space:pre-wrap;display:flex" id="31a2b359-24a0-4e5e-b1f1-29a5e27dc4d6"><div style="font-size:1.5em"><span class="icon">💡</span></div><div style="width:100%">사진 및 짥은 일기 공유기능으로 그룹별 추억을 관리해 주는 프로그램</div></figure><h3 id="2eebeed5-a7f1-40e1-9370-7a49eb0f2100" class="">👉 코드</h3><p id="bd0b77bb-57b0-42c9-a94d-f9515223b3c9" class=""><a href="https://github.com/chaneeii/PhotoDiary">https://github.com/chaneeii/PhotoDiary</a></p><p id="c4d2e727-6bba-4172-8f3a-27d46376d998" class="">
</p><hr id="00ae3dff-2ef0-4f2a-9f57-df8bbb7dcfdd"/><h3 id="4a2fb8df-91bc-443c-ade8-72419f111279" class="block-color-blue_background">채팅형 Clue 게임</h3><figure class="block-color-gray_background callout" style="white-space:pre-wrap;display:flex" id="9d677025-e46d-470b-9020-1fc4113d4f55"><div style="font-size:1.5em"><span class="icon">💡</span></div><div style="width:100%">사진 및 짥은 일기 공유기능으로 그룹별 추억을 관리해 주는 프로그램</div></figure><h3 id="310257f2-a933-4c39-9455-18f3cb1ecf63" class="">👉 코드</h3><p id="ce6df6ef-7c10-4d45-b339-c4fef3eb6d5a" class=""><a href="https://github.com/chaneeii/PhotoDiary">https://github.com/chaneeii/PhotoDiary</a></p><h3 id="f452eb54-98d1-4c40-9b8b-226e123b4985" class="">시연영상</h3><p id="4e36b209-75ce-487d-a6b4-7cff31b6dff5" class=""><a href="https://www.youtube.com/watch?v=ueLYXU-w4bg">https://www.youtube.com/watch?v=ueLYXU-w4bg</a></p><p id="b873e879-efb9-4c14-8a95-2db61f50940e" class="">
</p><h3 id="70fe9701-8a19-4bbc-9911-e7b53e5666ba" class="block-color-blue_background">기타</h3><h3 id="e4c3c569-a2b0-4be7-883b-979884f02969" class="">👉 코드</h3><p id="13d4430d-ce2c-4fcd-a673-c9c555dbe617" class=""><a href="https://github.com/miraniyam/CMProject">https://github.com/miraniyam/CMProject</a></p></div></article></body></html>