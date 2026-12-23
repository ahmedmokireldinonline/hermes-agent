# Console demo videos

Two presenter-led cuts of the same footage, one English and one Egyptian Arabic. Both are recorded from the live prototype and the showcase page, not from mock screenshots.

| Cut | Length | Narration | Captions |
|---|---|---|---|
| English | 2:26 | English voiceover | English, burned in |
| Arabic | 2:22 | Egyptian colloquial voiceover, technical terms left in English | Arabic, burned in, shaped right to left |

The 26 second clip in the `console-demo-v1` release stays as the trailer.

## Scene table

Both cuts share the same footage and the same scene order. Only the audio and the caption language differ, and the scene lengths follow each language's narration, so the Arabic cut is four seconds shorter.

| # | Scene | AR length | AR audio | EN length | EN audio |
|---|---|---|---|---|---|
| 01 | The problem | 11.8s | `scene-01-ar.wav` | 14.8s | `scene-01-en.wav` |
| 02 | What Hermes is | 13.8s | `scene-02-ar.wav` | 15.4s | `scene-02-en.wav` |
| 03 | Supplier price sweep | 18.8s | `scene-03-ar.wav` | 17.4s | `scene-03-en.wav` |
| 04 | Invoices and documents | 18.9s | `scene-04-ar.wav` | 17.8s | `scene-04-en.wav` |
| 05 | Outreach list and the approval gate | 17.0s | `scene-05-ar.wav` | 16.6s | `scene-05-en.wav` |
| 06 | What it saves | 14.4s | `scene-06-ar.wav` | 14.4s | `scene-06-en.wav` |
| 07 | Control: stop, approvals, ceiling | 12.3s | `scene-07-ar.wav` | 13.2s | `scene-07-en.wav` |
| 08 | Arabic console | 8.8s | `scene-08-ar.wav` | 9.6s | `scene-08-en.wav` |
| 09 | The four sectors | 13.6s | `scene-09-ar.wav` | 12.4s | `scene-09-en.wav` |
| 10 | Installation in person | 13.0s | `scene-10-ar.wav` | 14.9s | `scene-10-en.wav` |

Footage per scene: scenes 01 to 08 come from one recording of the console (idle, agents launched, steps advancing, the approval gate with Approve and Deny, approvals switched off, the Arabic layout, take-over opening and releasing). Scenes 09 and 10 come from a recording of the showcase page scrolling through the offer sections and the contact block.

## Swapping the narration

Each scene is its own clip with its own audio file, and the cut is a straight concatenation of the ten clips. To change the voice, re-record only the WAVs and rebuild:

1. Record `scene-01-xx.wav` to `scene-10-xx.wav` for the language you are changing.
2. Measure each file's length. Scene lengths in the build follow the audio length, so a longer take makes a longer scene and the footage holds on its last frame rather than stretching the words.
3. Rebuild with the build script used for the current cut: each scene takes its footage segment, stretches it up to twice its recorded speed, holds the last frame if the narration runs longer, burns the caption from the script text, and muxes the WAV.
4. Concatenate the ten scene clips and upload the result.

Nothing in the footage depends on the audio, so a presenter can replace the voiceover later without re-cutting the picture.

## Script

Both scripts are reproduced below, scene by scene, exactly as spoken.

### English

1. The problem: work that eats half a team's day. Opening sites, collecting prices, downloading invoices, filing documents, chasing people. And at the end of it, nobody can say what that work cost.
2. Hermes Agent is a console that runs several agents at the same time. Each agent has its own browser, its own profile, its own extension, and one task. Every step is recorded: which role ran it, which model, and what it cost.
3. Example one: a supplier price sweep. Four agents go to four sites. Each opens the product page, extracts the price and comes back with a number. The agent compares it to today's sheet, and if the gap passes your threshold it prepares a message with the difference and the reason.
4. Example two: invoices and documents. An agent opens the invoice portal, downloads twelve invoices, pulls the invoice number, the vendor and the amount, and files them by vendor. Arabic and English in the same pipeline, and anything unclear is set aside for a person to look at.
5. Example three: building an outreach list and following up. The agent gathers names from public pages, removes duplicates, writes a first message, and then stops. It does not send until you approve, and the approval shows the exact message on screen.
6. What it saves: a two hour task becomes minutes, one console replaces five open tools, and the price of every run is written on screen in cents. You know before you start, and you know when it is done.
7. Control stays with you. Stop one agent or stop them all in one action. Approvals are a switch you turn on or off. The daily spend ceiling is always on, whatever else is configured.
8. And the console is Arabic too, fully mirrored right to left, with numbers and model names kept as they are, because the work here is Arabic first.
9. The same system is configured for enterprises, for companies and shops, for schools and universities, and for shipping and logistics. Same engine; the workflow and the approval policy are what change.
10. And we install it ourselves, on your machines, with no sign-up, no download and no licence keys. We sit with the work first, then set the system around it. Talk to us and we start with the first step.

### Arabic (Egyptian colloquial)

1. المشكلة: شغل بياخد نص يوم فريق كامل. تفتح مواقع، تجمع أسعار، تنزّل فواتير، ترتّب ملفات، تتابع ناس. وفي الآخر ما حدش عارف الشغل ده كلّف كام.
2. Hermes Agent عبارة عن console بيشغّل كذا agent في نفس الوقت. كل agent ليه browser وبروفايل وإكستنشن لوحده، وشغال على مهمة واحدة، وكل خطوة مسجلة: مين نفّذها، وأنهي model، وكلفت كام.
3. أول مثال: متابعة أسعار الموردين. تشغّل أربع agents على أربع مواقع، كل واحد بيفتح صفحة المنتج، يستخرج السعر، ويرجع بالرقم. الـagent بيقارن مع سعر النهاردة، ولو الفرق عدّى الحد اللي انت حددته، بيجهّز لك رسالة فيها الفرق والسبب.
4. تاني مثال: الفواتير والمستندات. agent بيدخل بوابة الفواتير، بينزّل الاتناشر فاتورة، بيستخرج رقم الفاتورة والمورد والمبلغ، ويرتّبهم باسم المورد. عربي وإنجليزي في نفس المسار، والمستند اللي مش واضح بيتحط جنب عشان تشوفه بنفسك.
5. تالت مثال: بناء قايمة تواصل ومتابعتها. الـagent بيجمع الأسماء من الصفحات العامة، بيشيل المكرر، بيكتب رسالة أولى، وبعدها بيقف. مش بيبعت غير لما توافق انت، والـapproval بيوريك نص الرسالة بالحرف.
6. الفايدة بالأرقام: مهمة كانت بتاخد ساعتين بقت دقايق، وconsole واحد بدل خمس أدوات مفتوحة، وتكلفة كل تشغيل مكتوبة قصادك بالسنت. تعرف قبل ما تبدأ، وتعرف بعد ما تخلص.
7. التحكم كله في إيدك: توقف agent واحد أو توقف الكل بضغطة، والـapprovals سويتش انت اللي بتفتحه أو تقفله، وسقف الصرف اليومي شغال دايماً مهما كانت الإعدادات.
8. والـconsole بالعربي، مقلوب بالكامل من اليمين للشمال، والأرقام وأسماء الـmodels بتفضل زي ما هي. لأن الشغل هنا عربي الأول.
9. ونفس النظام بيتهيّأ للمؤسسات الكبيرة، والشركات والمتاجر، والمدارس والجامعات، وشركات الشحن واللوجستيات. نفس المحرك، بس اللي بيتغيّر هو الـworkflow وسياسة الموافقات.
10. والتنصيب بنعمله بإيدينا، على أجهزتكم، من غير تسجيل ولا تحميل ولا مفاتيح. بنقعد نفهم الشغل الأول، وبعدين نظبّط النظام عليه. اتكلم معانا ونبدأ من أول خطوة.

## What is not real

The console in the footage runs on mock data. Nothing in it sends an email, spends money or touches a live account. The screens are the working prototype at <https://ahmedmokireldinonline.github.io/hermes-agent/prototype/>, not the shipped product.
