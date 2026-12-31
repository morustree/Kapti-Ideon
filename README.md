# Kapti Ideon

**[English](#english)** · **[Português (Brasil)](#português-brasil)**

## English

Kapti Ideon is a free app that runs in your browser and uses Google's AI to turn video or audio recordings into a **full transcription (TXT)** and an **illustrated summary with insights (PDF)**.

* **It is a single file:** `kapti-ideon.html`. You open it with a double-click, and it runs in your browser, on your computer.
* **There is no** installer, website, dedicated server, sign-up or command line.
* **The artificial intelligence is Google's** (Gemini models), accessed with **your** key.
* **It is free software,** under the MIT license. The code is inside the HTML file itself, in readable form. Only the MP3 converter (LAME) and some PDF reader tables are not readable, because their authors distribute them already compiled or encoded, and the browser can only use them in that form.

**Language:** the app opens in Brazilian Portuguese and in dark mode. The icons in the top right corner switch it to English and to light mode. Choose the language **before you start**, because it also defines the language of the result:

| App language | Transcription | Summary |
|---|---|---|
| English | In the language spoken in the recording | In English |
| Portuguese | In Portuguese | In Portuguese |

### The app in pictures

[![How Kapti Ideon works](images/en/1-how-it-works.png)](images/en/1-how-it-works.png)

| 1. Load the files and read the terms | 2. Follow the progress |
|---|---|
| [![1. Load the files and read the terms](images/en/2-start.png)](images/en/2-start.png) | [![2. Follow the progress](images/en/3-progress.png)](images/en/3-progress.png) |
| **3. Check and download the result** | **4. Files you receive** |
| [![3. Check and download the result](images/en/4-result.png)](images/en/4-result.png) | [![4. Files you receive](images/en/5-files.png)](images/en/5-files.png) |

*Click an image to enlarge it. The recording, the people and the texts are fictitious, and the AI answers, times and token counts are simulated.*

**Contents:** [1. What to install](#1-what-to-install) · [2. How to use it](#2-how-to-use-it) · [3. Inputs](#3-inputs) · [4. Outputs](#4-outputs) · [5. What happens to your data](#5-what-happens-to-your-data) · [6. Your API key](#6-your-api-key) · [7. How the system works](#7-how-the-system-works) · [8. Quotas, errors and interruptions](#8-quotas-errors-and-interruptions) · [9. Limitations and restrictions](#9-limitations-and-restrictions) · [10. Disclaimer](#10-disclaimer) · [11. Measured performance](#11-measured-performance) · [12. Licenses](#12-licenses)

---

### 1. What to install

**To use the app, you only need a browser.** If you already have Chrome or Edge, you do not need to install anything.

| Item | Required? | What it is for | Made by | Where to download |
|---|---|---|---|---|
| **Google Chrome** | One of the two | Opens the app, reads the recording and saves the PDF | Google | https://www.google.com/chrome |
| **Microsoft Edge** | One of the two | The same; already included in Windows 10 and 11 | Microsoft | https://www.microsoft.com/edge |
| **Microsoft Office** or **LibreOffice** | No | Only to convert Word or PowerPoint files to PDF before loading them | Microsoft / The Document Foundation | https://www.office.com / https://www.libreoffice.org |

You also need a **Gemini API key**. It is not a program: you create it on Google's website, with your Google account, at https://aistudio.google.com/apikey.

The app **does not download or install anything**. The libraries it uses are already inside the HTML file; their authors and licenses are listed in `LICENSES.txt`. Download programs only from the official addresses above.

---

### 2. How to use it

1. Download `kapti-ideon.html`: on this GitHub page, click the file name and then the download button (*Download raw file*). Save it in a folder on your computer and open it with a double-click, in Chrome or Edge.
2. Click the language icon to switch to English, and paste your Gemini key.
3. Load the recording, a ready transcription, or both. If you wish, add support materials and a short context.
4. Read "Before you start" and check **"I have read this and may send this content to Google"**. Only then is the **Start** button enabled.
5. Follow the progress. You can use other tabs or minimize the window, but **do not close the page or let the computer sleep**.
6. At the end, click **Download transcription (TXT) and summary (PDF)**. The print window opens first: in *Destination*, choose **"Save as PDF"**. When you close it, the TXT is downloaded.
7. The app asks whether both files were saved. Check your folder and answer:
   * **Yes, I saved both:** everything the system generated is deleted from the browser.
   * **Not yet:** nothing is deleted, and you can download again.

**Transcription only.** When the transcription is complete but the summary is not, **Download only the transcription (TXT)** appears. This button also appears if the work stops or when you reopen the app. It does not delete anything or interrupt the work. If the speaker check is not finished, the app warns you: the final TXT may have corrected names.

**If the work stops or the page closes,** open the app again in the same browser. It shows the saved work and tells you which file to load, if one is needed:

* **Continue** resumes from where it stopped.
* **Start over** is for processing another recording. The app warns you that the progress will be lost: **OK** deletes everything the system generated, and **Cancel** deletes nothing.

---

### 3. Inputs

| Input | Formats | Notes |
|---|---|---|
| **Recording** | MP4, MKV, MOV, WebM, M4A, MP3, WAV | Must have audio |
| **Ready transcription** | TXT or SRT | From this app or another program |
| **Support materials** (optional) | PDF, TXT, PNG, JPG | Slides, articles, notes |
| **Context** (optional) | Short text | Project, subject or acronyms |
| **API key** | Text | See [section 6](#6-your-api-key) |

You must load at least the recording or the transcription. What the app does depends on the combination:

| What you load | What the app does |
|---|---|
| Recording only | Transcribes it and writes the summary. |
| Transcription only | Goes straight to the summary. There are no video screens, and names appear only if they are already in the text. |
| Transcription and support materials | Writes the summary from both. The pages discussed may become figures. |
| Transcription and recording | Listens to the audio and reads the screens (if there is video) to check, correct and complement the transcription, and creates a new TXT. It uses as much quota as a new transcription. |

**Word and PowerPoint:** Google does not accept `.docx` or `.pptx`. **Export or print the file to PDF** (in Office, LibreOffice or Google Docs) and load the PDF.

**Very large materials:** the app does not limit the size; Google's model decides whether to accept them. A PDF with many pages, or several files at once, may cause **errors, slowness or freezing in Google AI Studio** and stop the execution. Prefer files with only the pages that matter.

---

### 4. Outputs

| File | Content |
|---|---|
| `<name>_Transcricao.txt` | Transcription with times, speaker names and a description of each screen |
| `<name>_Resumo_IA.pdf` | Summary with insights and figures, saved through the browser's print window |

The file names, the first line of the TXT and the word "TELA" ("screen") in it are in Portuguese in both languages. The two files are always downloaded together, at the end. The TXT can also be downloaded on its own while the summary is not ready. The time, tokens and model of each stage appear in a table on the screen.

The summary includes only the sections that have content: metadata, pending items, overview table, visual explanations, line of reasoning, questions, concepts, case studies, review questions, synthesis, AI insights, checklist and sources. In it:

* **AI:** marks what the model added and was not said in the recording.
* **Check:** points out what seems incorrect or doubtful.
* The **AI Insights** section connects parts of the recording, screens, materials and knowledge of the field. Everything in it is generated by AI.
* **Acronyms:** if the AI spells out an acronym whose meaning is not in the transcription or in the materials, the app adds a warning to the paragraph. This check is automatic and may miss some cases.
* A notice at the beginning and at the end states that the document was generated by AI, which models were used and which files were provided.

---

### 5. What happens to your data

Only two parties process your data: **your browser**, on your computer, and **Google**. The author of the app receives nothing: there is no dedicated server, usage tracking or advertising.

| Data | What is done | Where | By whom |
|---|---|---|---|
| Original video or audio file | Reading, conversion of the audio to MP3, capture and cropping of the screens | Your computer | Browser. **The original file is not sent.** |
| Converted audio | Upload and transcription | Google | Gemini 4 Hydrogen or Gemini Helium |
| Images of the screens and of the participant tiles (they may show faces and names) | Upload and reading of the content and of who is speaking | Google | Gemini 4 Hydrogen or Gemini Helium |
| Transcription, support materials, context and file names | Upload, for the transcription and the summary | Google | Gemini 4 Hydrogen or Gemini Helium |
| Stage and text of an error | Upload, only if the execution stops because of certain errors | Google | Gemini 3.8 Flash |
| API key | Goes with each request, to identify you | Google | Gemini API |
| Assembly of the TXT, the summary and the PDF | All local | Your computer | Browser |

**What is stored, and for how long**

| Where | What | Until when |
|---|---|---|
| Browser | Language, color mode and number of requests of the day | Until you clear the browser data |
| Browser | Key, **only if you click save** | Until you click delete |
| Browser | Temporary work files, **without protection**: screen images, audio pauses, transcription (including partial text), AI answers and finished summary | Until you confirm that you saved the TXT and the PDF, or until you click **Start over** and **OK** |
| Google | Audio, PDFs and support images uploaded as files | The app deletes them when it finishes, fails or is canceled. If the page is closed before that, Google deletes them within 48 hours. |
| Google | Content of the requests | According to Google's terms, below |

**About the temporary files**

* They stay in the **browser's internal storage** (IndexedDB), on your computer. There is no working folder.
* They are written to disk as soon as each stage ends. While the AI transcribes, the text received is saved every 3 seconds.
* While they exist, they can be read by other HTML files on the computer opened in the same browser and by anyone who uses your browser profile.
* Clearing the browser data also deletes them. In a private window, they disappear when the window is closed.
* **Your recording and your support materials are never changed or deleted.** The deletion also does not affect the saved key, the language or the color mode.

**Get the consent of the people whose voice, name or image appears in the recording, as required by the applicable law, such as the GDPR in the European Union or the LGPD in Brazil.**

**How to check where the data goes:** in the browser, press F12, open the *Network* tab and use the app. The only external requests go to `generativelanguage.googleapis.com`. The HTML file itself contains a security policy that blocks any other address.

**How Google handles the content**

* **Key from a free project:** Google may use the content you send to improve its own products, and human reviewers may read it, **even if the app deletes the files**. Do not send confidential material.
* **Project with active billing:** Google states that it does not use the content for that purpose, but it keeps logs for a limited time to detect abuse.
* Official terms: https://ai.google.dev/gemini-api/terms

---

### 6. Your API key

* Each person uses their own key. It is used **only between your browser and Google**.
* By default, **nothing is saved**: the key disappears when the page is closed.
* With **Save key in this browser**, it stays only in your browser, but **without protection**. It can be read by malicious extensions, by other HTML files on the computer opened in the same browser and by anyone who uses your browser profile.
* Anyone who gets the key can use up your quota or, if the project has active billing, **generate charges**. Prefer a key from a free project and do not use it on a shared computer.
* **Delete key from this browser** erases the saved copy, but **does not cancel the key at Google**: it remains valid. To cancel it, delete it in [Google AI Studio](https://aistudio.google.com/apikey). Do this whenever you suspect that someone has read it.

---

### 7. How the system works

**AI models**

| Model | Reasoning | Use |
|---|---|---|
| Gemini 4 Hydrogen | High, always | All the stages marked **AI** below |
| Gemini Helium | High, always | The same stages, only when the daily quota of Gemini 4 Hydrogen runs out |
| Gemini 3.8 Flash | Google's default | Only if the execution stops because of an error, to explain the reason and guide you |

**Automatic model switch.** If Google answers that the daily limit of Gemini 4 Hydrogen has been reached, the app repeats the same request with Gemini Helium, without stopping, and keeps using it until the end of that execution. Other errors do not cause the switch. A new or resumed execution starts again with Gemini 4 Hydrogen. The switch appears in the log, in the table of time and tokens and in the notice in the PDF.

**Stages**

| Stage | Where | What it does |
|---|---|---|
| Model availability | **AI** | A minimal request, before any material is sent. |
| Screens | Computer | Finds when the screen changed, merges repeated screens and crops out the Meet, Zoom or Teams interface. |
| Audio pauses | Computer | Divides the audio into parts of up to 45 min (video) or 60 min (audio only), cutting at pauses. The parts are sent one after the other. |
| Transcription | **AI** | Receives each part of the audio, the screens and the support materials. The app rejects a truncated answer and continues from where it stopped. |
| Speakers | **AI** | In video calls, reads which participant was highlighted and corrects swapped or generic names. |
| Summary texts | **AI** | Writes the sections and the insights. |
| Figure notes | **AI** | Explains each screen or page. |
| Assembly | Computer | Builds the document, with each section and each figure only once. |

---

### 8. Quotas, errors and interruptions

The app **sets no limits of its own**: it uses the quota that Google gives your key. With a free key, the usual limits are 5 requests and 250 thousand tokens per minute, and 20 requests per day, **for each model**. Check yours on the [AI Studio rate limit page](https://aistudio.google.com/rate-limit). An 83-minute recording uses about 6 requests if nothing fails; a 7-hour recording used 28, including the failures.

| Situation | What the app does |
|---|---|
| Per-minute limit | Waits for the time requested by Google and tries up to 3 times. |
| Overloaded model | Tries up to 7 times, for about 13 minutes. |
| Connection failure | Tries up to 4 times. |
| The AI sends no data for 10 min | Interrupts the request and tries up to 3 times. The screen shows how long ago the last data arrived. |
| Incomplete answer | Keeps the valid part and asks for the rest, or repeats the request. |
| Daily limit of Gemini 4 Hydrogen | Continues with Gemini Helium, without stopping. |
| Daily limit of both models | Stops and saves the progress. The quota is renewed at midnight Pacific Time. |
| Refused request or unknown error | Stops, shows the reason given by Google and asks Gemini 3.8 Flash for guidance. |

**Each attempt is a new request and may consume quota or tokens, even if it fails.**

**To continue after a stop,** open the app in the same browser and click **Continue**. Changing the key does not discard anything. What has already been done is not repeated.

**Power failure or browser forced to close**

| Moment | What is recovered | What is lost |
|---|---|---|
| During the analysis of the screens or pauses | The stages already finished | The stage in progress, which is done again on the computer |
| During the transcription | All the finished parts and, if there is at least one minute of speech, the text received for the current part | The last few seconds received and the last speech, which are requested again |
| During the speaker check, the summary or the figures | Everything that finished before | The answer in progress, which is requested again and uses another request |
| With the summary ready | Everything: the app reopens with the download button | Nothing |

Recovery depends on the disk and on the browser. If the browser storage is cleared, or if the browser does not allow saving, the progress is lost; in the second case, the app warns you during the work.

---

### 9. Limitations and restrictions

**Limitations**

* The AI may get names, numbers, equations and inaudible parts wrong, or add something incorrect. Check anything important in the recording.
* Very small changes on the screen may not produce a figure, and cropping may fail on unusual screens.
* Slides that appear gradually may produce several similar figures.
* The speaker check depends on the visual highlight of the video call. It does not exist for audio-only recordings.
* The "Requests today" counter considers only this browser. The official number is in AI Studio.
* The app depends on Google's services. If Google changes models, prices, quotas or rules, it may stop working until it is updated.
* Two jobs cannot be saved at the same time: to process another recording, finish the current one or click **Start over**.
* The test with the real model was done in Portuguese. The English mode has not been tested with the real model yet.

**Restrictions**

* **Memory:** in tests with a synthetic 7-hour video that imitates camera footage, Chrome used up to **about 2 GB** (1.7 GB for the app page alone). With a 15-minute video, it used about 1 GB. The peak occurs during the analysis of the screens. On computers with little memory, **close other tabs and heavy programs** before you start; if the memory runs out, the page may close, and the work continues from the last saved stage.
* It requires internet access, a Google account and a valid key. The Gemini API is not available in every country.
* It was tested in Chrome 159. Edge has the same base. **Firefox and Safari were not tested.**
* It was made for computers, not for mobile phones.
* Videos with an encoding that the browser cannot read must be converted to MP4 (H.264 + AAC).
* The page must stay open, and the computer must stay on, until the end.
* Do not use it for confidential material with a key from a free project.
* It does not accept Word or PowerPoint files directly.

---

### 10. Disclaimer

This software is free and provided **"as is"**, without warranty of operation, accuracy or fitness for any purpose. The author has no ties to Google and is not liable for damages, losses or costs arising from its use.

**By using the system, you are solely responsible for:**

* **what you send to Google** and having authorization to use the recordings and materials;
* **charges made by Google**, if your key belongs to a paid project;
* **the use of your quota and tokens** caused by the system;
* **keeping your API key safe and secret**;
* **checking the generated content** before using it, publishing it or making decisions based on it.

**Failed requests may also cost you.** They can consume quota or tokens and can generate charges on paid plans, **even if they end in an error or an incomplete answer, that is, without the service being delivered**. The author does not control this and does not give refunds.

---

### 11. Measured performance

These are **single tests**, done on 30 December 2026. Use them only as an order of magnitude.

| Test material | Recording A | Recording B |
|---|---|---|
| MP4 video (H.264 + AAC) | 190 MB, 1 h 23 min 01 s | 201 MB, 1 h 06 min 35 s |
| Support material | None | 3.8 MB PDF with 59 slides |

**Local processing by this app** (Chrome 159 on Linux, with simulated AI answers)

| Stage | Recording A | Recording B |
|---|---:|---:|
| Screens: find, capture and crop | 48 s | 1 min 06 s |
| Audio pauses | 22 s | 15 s |
| Audio conversion, 2 parts | 36 s | 28 s |
| Crops for the speaker check | 11 s | 12 s |
| **Local total** | **1 min 57 s** | **2 min 01 s** |
| Distinct screens / cropped without the interface | 44 / 41 | 34 / 23 |

**Complete execution, with the real model** (Recording C, free key, high reasoning)

A 670 MB MP4 video, 7 h 07 min 04 s long, with a resolution of 640 × 360 and no support material, on a Windows computer.

| Stage | Model | Requests | Time | Input | Answer | Reasoning |
|---|---|---:|---:|---:|---:|---:|
| Model availability | Hydrogen and Helium | 4 | 2 min 04 s | 156 | 8 | 152 |
| Transcription, 10 parts | Gemini 4 Hydrogen | 10 | 57 min 59 s | 1,288,420 | 98,723 | 141,131 |
| Speaker names | Gemini 4 Hydrogen | 1 | 2 min 43 s | 2,452 | 322 | 1,123 |
| Summary texts | Gemini 4 Hydrogen | 1 | 5 min 00 s | 84,598 | 14,522 | 12,415 |
| Notes for 60 figures | Gemini 4 Hydrogen | 1 | 2 min 41 s | 153,153 | 8,621 | 25,398 |
| Notes for 93 figures | Gemini Helium | 3 | 4 min 03 s | 395,334 | 13,864 | 33,846 |
| Failed requests | Gemini 4 Hydrogen | 8 | 33 min 04 s | 0 | 0 | 0 |
| Processing on the computer | none | 0 | 19 min 28 s | 0 | 0 | 0 |
| **Total recorded by the app** | | **28** | **2 h 16 min 52 s** | **1,924,113** | **136,060** | **214,065** |

The Input, Answer and Reasoning columns are in tokens.

* **Total:** includes waiting and upload time.
* **Errors:** six for an overloaded model (503) and two for quota (429). One request went 20 min 10 s without an answer before failing; this led to the limit of 10 minutes without data. A third quota error, of 123 s, was not included in the table.
* **Stops:** the daily quota interrupted the execution. The test finished with a copy of the app running on Gemini Helium. **The automatic switch was created later** and, so far, has been tested only with simulated answers.
* **Repetitions:** that version analyzed the screens (130 to 149 s each time) and the pauses (94 and 96 s) again every time it resumed. This version saves them.
* **Result:** 556 speeches, 384 screens found and 153 figures.

---

### 12. Licenses

The app has the MIT license: you may use, copy, modify and distribute it, as long as you keep the license notice. The libraries included in the HTML file have their own licenses. All of them are in `LICENSES.txt`. **If you redistribute the app, include that file.**

---

## Português (Brasil)

O Kapti Ideon é um aplicativo gratuito que roda no navegador e usa a IA do Google para transformar gravações de vídeo ou áudio em **transcrição completa (TXT)** e **resumo ilustrado com insights (PDF)**.

* **É um único arquivo:** `kapti-ideon.html`. Você abre com dois cliques, e ele roda no seu navegador, no seu computador.
* **Não há** instalador, site, servidor próprio, cadastro nem linha de comando.
* **A inteligência artificial é do Google** (modelos Gemini), acessada com a **sua** chave.
* **É software livre,** com licença MIT. O código está dentro do próprio HTML, em forma legível. Só o conversor de MP3 (LAME) e algumas tabelas do leitor de PDF não são legíveis, porque os autores os distribuem já compilados ou codificados, e o navegador só consegue usá-los nessa forma.

**Idioma:** o app abre em português do Brasil e no modo noturno. Os ícones no canto superior direito trocam para o inglês e para o modo diurno. Escolha o idioma **antes de iniciar**, porque ele também define o idioma do resultado:

| Idioma do app | Transcrição | Resumo |
|---|---|---|
| Português | Em português | Em português |
| Inglês | No idioma falado na gravação | Em inglês |

### O app em imagens

[![Como o Kapti Ideon funciona](images/pt-BR/1-how-it-works.png)](images/pt-BR/1-how-it-works.png)

| 1. Carregue os arquivos e leia os termos | 2. Acompanhe o andamento |
|---|---|
| [![1. Carregue os arquivos e leia os termos](images/pt-BR/2-start.png)](images/pt-BR/2-start.png) | [![2. Acompanhe o andamento](images/pt-BR/3-progress.png)](images/pt-BR/3-progress.png) |
| **3. Confira e baixe o resultado** | **4. Arquivos que você recebe** |
| [![3. Confira e baixe o resultado](images/pt-BR/4-result.png)](images/pt-BR/4-result.png) | [![4. Arquivos que você recebe](images/pt-BR/5-files.png)](images/pt-BR/5-files.png) |

*Clique em uma imagem para ampliá-la. A gravação, as pessoas e os textos são fictícios, e as respostas da IA, os tempos e os tokens são simulados.*

**Conteúdo:** [1. O que instalar](#1-o-que-instalar) · [2. Como usar](#2-como-usar) · [3. Entradas](#3-entradas) · [4. Saídas](#4-saídas) · [5. O que é feito com os dados](#5-o-que-é-feito-com-os-dados) · [6. Sua chave de API](#6-sua-chave-de-api) · [7. Como o sistema funciona](#7-como-o-sistema-funciona) · [8. Cotas, erros e interrupções](#8-cotas-erros-e-interrupções) · [9. Limitações e restrições](#9-limitações-e-restrições) · [10. Isenção de responsabilidade](#10-isenção-de-responsabilidade) · [11. Desempenho medido](#11-desempenho-medido) · [12. Licenças](#12-licenças)

---

### 1. O que instalar

**Para usar o app, só um navegador.** Se você já tem o Chrome ou o Edge, não precisa instalar nada.

| Item | Precisa? | Para que serve | Quem faz | De onde baixar |
|---|---|---|---|---|
| **Google Chrome** | Um dos dois | Abre o app, lê a gravação e salva o PDF | Google | https://www.google.com/chrome |
| **Microsoft Edge** | Um dos dois | O mesmo; já vem no Windows 10 e 11 | Microsoft | https://www.microsoft.com/edge |
| **Microsoft Office** ou **LibreOffice** | Não | Só para converter Word ou PowerPoint em PDF antes de carregar | Microsoft / The Document Foundation | https://www.office.com / https://www.libreoffice.org |

Você também precisa de uma **chave de API do Gemini**. Ela não é um programa: você a cria no site do Google, com a sua conta Google, em https://aistudio.google.com/apikey.

O app **não baixa nem instala nada**. As bibliotecas que ele usa já estão dentro do HTML; os autores e as licenças estão em `LICENSES.txt`. Baixe os programas somente dos endereços oficiais acima.

---

### 2. Como usar

1. Baixe `kapti-ideon.html`: nesta página do GitHub, clique no nome do arquivo e depois no botão de download (*Download raw file*). Guarde-o em uma pasta do seu computador e abra-o com dois cliques, no Chrome ou no Edge.
2. Cole a sua chave do Gemini.
3. Carregue a gravação, uma transcrição pronta ou as duas. Se quiser, adicione materiais de apoio e um contexto curto.
4. Leia "Antes de iniciar" e marque **"Li e posso enviar este conteúdo para o Google"**. Só então o botão **Iniciar** é habilitado.
5. Acompanhe o andamento. Você pode usar outras abas ou minimizar a janela, mas **não feche a página nem deixe o computador dormir**.
6. No fim, clique em **Baixar transcrição (TXT) e resumo (PDF)**. Primeiro, abre-se a janela de impressão: em *Destino*, escolha **"Salvar como PDF"**. Ao fechá-la, o TXT é baixado.
7. O app pergunta se os dois arquivos foram salvos. Confira a sua pasta e responda:
   * **Sim, salvei os dois:** tudo o que o sistema gerou é excluído do navegador.
   * **Ainda não:** nada é excluído, e você pode baixar de novo.

**Só a transcrição.** Quando ela fica completa e o resumo ainda não, aparece **Baixar só a transcrição (TXT)**. Esse botão também aparece se o trabalho parar ou quando você reabrir o app. Ele não exclui nada nem interrompe o trabalho. Se a conferência dos nomes não tiver terminado, o app avisa: o TXT final pode trazer nomes corrigidos.

**Se o trabalho parar ou a página fechar,** abra o app de novo no mesmo navegador. Ele mostra o trabalho guardado e diz qual arquivo carregar, se for preciso:

* **Continuar** retoma do ponto em que parou.
* **Recomeçar** serve para tratar outra gravação. O app avisa que o progresso será perdido: **OK** exclui tudo o que o sistema gerou, e **Cancelar** não exclui nada.

---

### 3. Entradas

| Entrada | Formatos | Observação |
|---|---|---|
| **Gravação** | MP4, MKV, MOV, WebM, M4A, MP3, WAV | Precisa ter áudio |
| **Transcrição pronta** | TXT ou SRT | Deste app ou de outro programa |
| **Materiais de apoio** (opcional) | PDF, TXT, PNG, JPG | Slides, artigos, anotações |
| **Contexto** (opcional) | Texto curto | Projeto, tema ou siglas |
| **Chave de API** | Texto | Veja a [seção 6](#6-sua-chave-de-api) |

É preciso carregar ao menos a gravação ou a transcrição. O que o app faz depende da combinação:

| O que você carrega | O que o app faz |
|---|---|
| Só a gravação | Transcreve e faz o resumo. |
| Só a transcrição | Vai direto ao resumo. Não há telas do vídeo, e os nomes só aparecem se já estiverem no texto. |
| Transcrição e materiais de apoio | Faz o resumo lendo os dois. As páginas discutidas podem virar figuras. |
| Transcrição e gravação | Ouve o áudio e lê as telas (se houver vídeo) para conferir, corrigir e complementar a transcrição, e gera um novo TXT. Usa tanta cota quanto uma transcrição nova. |

**Word e PowerPoint:** o Google não aceita `.docx` nem `.pptx`. **Exporte ou imprima o arquivo em PDF** (no Office, LibreOffice ou Google Docs) e carregue o PDF.

**Materiais muito grandes:** o app não limita o tamanho; quem decide se aceita é o modelo do Google. Um PDF com muitas páginas, ou vários arquivos de uma vez, pode causar **erro, lentidão ou travamento no Google AI Studio** e interromper a execução. Prefira arquivos só com as páginas que importam.

---

### 4. Saídas

| Arquivo | Conteúdo |
|---|---|
| `<nome>_Transcricao.txt` | Transcrição com tempos, nomes de quem fala e a descrição de cada tela |
| `<nome>_Resumo_IA.pdf` | Resumo com insights e figuras, salvo pela impressão do navegador |

Os dois são baixados sempre juntos, no fim. O TXT também pode ser baixado sozinho enquanto o resumo não fica pronto. O tempo, os tokens e o modelo de cada etapa aparecem em uma tabela na tela.

O resumo traz só as seções que tiverem conteúdo: metadados, pendências, tabela panorâmica, explicações visuais, linha de raciocínio, perguntas, conceitos, estudos de caso, questões para revisão, síntese, insights da IA, checklist e fontes. Nele:

* **IA:** marca o que o modelo acrescentou e não foi dito na gravação.
* **Verificar:** aponta o que parece incorreto ou duvidoso.
* A seção **Insights da IA** cruza partes da gravação, telas, materiais e conhecimento da área. Tudo nela é gerado por IA.
* **Siglas:** se a IA escrever por extenso uma sigla cujo significado não está na transcrição nem nos materiais, o app acrescenta um aviso no parágrafo. A conferência é automática e pode deixar passar algum caso.
* Um aviso no início e no fim informa que o documento foi gerado por IA, quais modelos foram usados e quais arquivos foram fornecidos.

---

### 5. O que é feito com os dados

Só duas partes tratam os seus dados: **o seu navegador**, no seu computador, e **o Google**. O autor do app não recebe nada: não há servidor próprio, estatística de uso nem publicidade.

| Dado | O que é feito | Onde | Por quem |
|---|---|---|---|
| Arquivo de vídeo ou áudio original | Leitura, conversão do áudio para MP3, captura e recorte das telas | Seu computador | Navegador. **O arquivo original não é enviado.** |
| Áudio convertido | Envio e transcrição | Google | Gemini 4 Hydrogen ou Gemini Helium |
| Imagens das telas e dos quadros de participantes (podem mostrar rostos e nomes) | Envio e leitura do conteúdo e de quem está falando | Google | Gemini 4 Hydrogen ou Gemini Helium |
| Transcrição, materiais de apoio, contexto e nomes dos arquivos | Envio, para a transcrição e o resumo | Google | Gemini 4 Hydrogen ou Gemini Helium |
| Etapa e texto de um erro | Envio, só se a execução parar por certos erros | Google | Gemini 3.8 Flash |
| Chave de API | Acompanha cada pedido, para identificar você | Google | API do Gemini |
| Montagem do TXT, do resumo e do PDF | Tudo local | Seu computador | Navegador |

**O que fica guardado, e por quanto tempo**

| Onde | O quê | Até quando |
|---|---|---|
| Navegador | Idioma, modo de cor e número de pedidos do dia | Até você limpar os dados do navegador |
| Navegador | Chave, **somente se você clicar em guardar** | Até você clicar em excluir |
| Navegador | Arquivos temporários do trabalho, **sem proteção**: imagens das telas, pausas do áudio, transcrição (inclusive parcial), respostas da IA e resumo pronto | Até você confirmar que salvou o TXT e o PDF, ou até clicar em **Recomeçar** e **OK** |
| Google | Áudio, PDFs e imagens de apoio enviados como arquivo | O app os apaga ao terminar, falhar ou ser cancelado. Se a página for fechada antes, o Google os apaga em até 48 horas. |
| Google | Conteúdo dos pedidos | Conforme os termos do Google, abaixo |

**Sobre os arquivos temporários**

* Ficam no **armazenamento interno do navegador** (IndexedDB), no seu computador. Não há pasta de trabalho.
* São gravados no disco assim que cada etapa termina. Enquanto a IA transcreve, o texto recebido é gravado a cada 3 segundos.
* Enquanto existirem, podem ser lidos por outros arquivos HTML do computador abertos no mesmo navegador e por quem usa o seu perfil do navegador.
* Limpar os dados do navegador também os apaga. Em uma janela anônima, eles somem quando ela fecha.
* **A sua gravação e os seus materiais de apoio nunca são alterados nem apagados.** A exclusão também não atinge a chave guardada, o idioma e o modo de cor.

**Obtenha a concordância das pessoas cuja voz, nome ou imagem aparecem na gravação, conforme a lei aplicável, como a LGPD.**

**Como conferir para onde os dados vão:** no navegador, pressione F12, abra a aba *Rede* (*Network*) e use o app. Os únicos pedidos externos vão para `generativelanguage.googleapis.com`. O próprio HTML contém uma política de segurança que bloqueia qualquer outro endereço.

**Como o Google trata o conteúdo**

* **Chave de projeto gratuito:** o Google pode usar o conteúdo enviado para melhorar os próprios produtos, e revisores humanos podem lê-lo, **mesmo que o app apague os arquivos**. Não envie material sigiloso.
* **Projeto com faturamento ativo:** o Google declara não usar o conteúdo para esse fim, mas mantém registros por tempo limitado para detectar abusos.
* Termos oficiais: https://ai.google.dev/gemini-api/terms

---

### 6. Sua chave de API

* Cada pessoa usa a própria chave. Ela é usada **somente entre o seu navegador e o Google**.
* Por padrão, **nada é guardado**: a chave some quando a página é fechada.
* Com **Guardar chave neste navegador**, ela fica só no seu navegador, mas **sem proteção**. Podem lê-la: extensões maliciosas, outros arquivos HTML do computador abertos no mesmo navegador e quem usa o seu perfil do navegador.
* Quem obtiver a chave pode gastar a sua cota ou, se o projeto tiver faturamento ativo, **gerar cobranças**. Prefira uma chave de projeto gratuito e não a use em computador compartilhado.
* **Excluir chave deste navegador** apaga a cópia guardada, mas **não cancela a chave no Google**: ela continua válida. Para cancelá-la, apague-a no [Google AI Studio](https://aistudio.google.com/apikey). Faça isso sempre que suspeitar que alguém a leu.

---

### 7. Como o sistema funciona

**Modelos de IA**

| Modelo | Raciocínio | Uso |
|---|---|---|
| Gemini 4 Hydrogen | Alto (*high*), sempre | Todas as etapas marcadas com **IA** abaixo |
| Gemini Helium | Alto (*high*), sempre | As mesmas etapas, somente quando a cota diária do Gemini 4 Hydrogen acaba |
| Gemini 3.8 Flash | Padrão do Google | Só se a execução parar por erro, para explicar o motivo e orientar |

**Troca automática de modelo.** Se o Google responder que o limite diário do Gemini 4 Hydrogen foi atingido, o app repete o mesmo pedido no Gemini Helium, sem parar, e segue com ele até o fim daquela execução. Outros erros não provocam a troca. Uma nova execução ou retomada começa de novo pelo Gemini 4 Hydrogen. A troca aparece no registro, na tabela de tempos e tokens e no aviso do PDF.

**Etapas**

| Etapa | Onde | O que faz |
|---|---|---|
| Disponibilidade do modelo | **IA** | Um pedido mínimo, antes de enviar qualquer material. |
| Telas | Computador | Descobre quando a tela mudou, junta as repetidas e recorta a interface do Meet, Zoom ou Teams. |
| Pausas do áudio | Computador | Divide o áudio em partes de até 45 min (vídeo) ou 60 min (só áudio), cortando em pausas. As partes são enviadas em sequência. |
| Transcrição | **IA** | Recebe cada parte do áudio, as telas e os materiais de apoio. O app recusa resposta cortada e continua de onde ela parou. |
| Quem fala | **IA** | Em videochamadas, lê qual participante estava destacado e corrige nomes trocados ou genéricos. |
| Textos do resumo | **IA** | Escreve as seções e os insights. |
| Fichas das figuras | **IA** | Explica cada tela ou página. |
| Montagem | Computador | Monta o documento, com cada seção e cada figura uma única vez. |

---

### 8. Cotas, erros e interrupções

O app **não impõe limites**: usa a cota que o Google der à sua chave. Na chave gratuita, os limites usuais são 5 pedidos e 250 mil tokens por minuto, e 20 pedidos por dia, **para cada modelo**. Confira os seus na [página de limites do AI Studio](https://aistudio.google.com/rate-limit). Uma gravação de 83 minutos usa cerca de 6 pedidos, se nada falhar; uma de 7 horas usou 28, incluindo as falhas.

| Situação | O que o app faz |
|---|---|
| Limite por minuto | Espera o tempo pedido pelo Google e tenta até 3 vezes. |
| Modelo sobrecarregado | Tenta até 7 vezes, por cerca de 13 minutos. |
| Falha de conexão | Tenta até 4 vezes. |
| A IA fica 10 min sem enviar nenhum dado | Interrompe o pedido e tenta até 3 vezes. A tela mostra há quanto tempo o último dado chegou. |
| Resposta incompleta | Aproveita a parte válida e pede o restante, ou repete o pedido. |
| Limite diário do Gemini 4 Hydrogen | Continua com o Gemini Helium, sem parar. |
| Limite diário dos dois modelos | Para e guarda o progresso. A cota volta à meia-noite do horário do Pacífico (4h ou 5h em Brasília). |
| Pedido recusado ou erro desconhecido | Para, mostra o motivo dado pelo Google e pede uma orientação ao Gemini 3.8 Flash. |

**Cada tentativa é um novo pedido e pode consumir cota ou tokens, mesmo que falhe.**

**Para continuar depois de uma parada,** abra o app no mesmo navegador e clique em **Continuar**. Trocar a chave não descarta nada. O que já foi feito não se repete.

**Queda de energia ou navegador fechado à força**

| Momento | O que se recupera | O que se perde |
|---|---|---|
| Durante a análise das telas ou das pausas | As etapas já terminadas | A etapa em andamento, que é refeita no computador |
| Durante a transcrição | Todas as partes prontas e, se já houver ao menos um minuto de falas, o texto recebido da parte atual | Os últimos segundos recebidos e a última fala, que são pedidos de novo |
| Durante os nomes, o resumo ou as figuras | Tudo o que terminou antes | A resposta em andamento, que é pedida de novo e consome outro pedido |
| Com o resumo pronto | Tudo: o app reabre já com o botão de download | Nada |

A recuperação depende do disco e do navegador. Se o armazenamento do navegador for limpo ou se ele não permitir a gravação, o progresso se perde; nesse último caso, o app avisa durante o trabalho.

---

### 9. Limitações e restrições

**Limitações**

* A IA pode errar nomes, números, equações e trechos inaudíveis, ou acrescentar algo incorreto. Confira o que for importante na gravação.
* Mudanças muito pequenas na tela podem não gerar uma figura, e o recorte pode falhar em telas incomuns.
* A conferência de quem fala depende do destaque visual da videochamada. Não existe em gravações só de áudio.
* O contador "Pedidos hoje" considera só este navegador. O valor oficial está no AI Studio.
* O app depende dos serviços do Google. Se o Google mudar modelos, preços, cotas ou regras, ele pode parar de funcionar até ser atualizado.
* Slides que surgem aos poucos podem gerar várias figuras parecidas.
* Dois trabalhos não ficam guardados ao mesmo tempo: para tratar outra gravação, termine o atual ou clique em **Recomeçar**.
* O teste com o modelo real foi feito em português. O modo em inglês ainda não foi testado com o modelo real.

**Restrições**

* **Memória:** em testes com um vídeo sintético de 7 horas, que imita uma filmagem por câmera, o Chrome chegou a usar **cerca de 2 GB** (1,7 GB só na página do app). Com um vídeo de 15 minutos, usou cerca de 1 GB. O pico ocorre na análise das telas. Em computadores com pouca memória, **feche outras abas e programas pesados** antes de iniciar; se a memória acabar, a página pode fechar, e o trabalho continua da última etapa guardada.
* Exige internet, uma conta Google e uma chave válida. A API do Gemini não está disponível em todos os países.
* Foi testado no Chrome 159. O Edge usa a mesma base. **Firefox e Safari não foram testados.**
* Foi feito para computador, não para celular.
* Vídeos com codificação que o navegador não lê precisam ser convertidos para MP4 (H.264 + AAC).
* A página deve ficar aberta, e o computador, ligado, até o fim.
* Não use para material sigiloso com chave de projeto gratuito.
* Não aceita Word nem PowerPoint diretamente.

---

### 10. Isenção de responsabilidade

Este software é gratuito e fornecido **"no estado em que se encontra"**, sem garantia de funcionamento, de exatidão ou de adequação a qualquer finalidade. O autor não tem vínculo com o Google e não se responsabiliza por danos, perdas ou custos decorrentes do uso.

**Ao usar o sistema, você é o único responsável:**

* **pelo que envia ao Google** e por ter autorização para usar as gravações e os materiais;
* **por cobranças feitas pelo Google**, se a sua chave estiver em um projeto pago;
* **pelo consumo da sua cota e dos seus tokens** causado pelo uso do sistema;
* **pela guarda e pelo sigilo da sua chave de API**;
* **pela conferência do conteúdo gerado** antes de usá-lo, de publicá-lo ou de tomar decisões com base nele.

**Pedidos que falham também podem custar.** Eles podem consumir cota ou tokens e podem gerar cobrança em planos pagos, **mesmo que terminem em erro ou resposta incompleta, ou seja, sem a realização do serviço**. O autor não controla isso e não faz reembolso.

---

### 11. Desempenho medido

São **testes únicos**, de 30/12/2026. Servem como ordem de grandeza.

| Material de teste | Gravação A | Gravação B |
|---|---|---|
| Vídeo MP4 (H.264 + AAC) | 190 MB, 1 h 23 min 01 s | 201 MB, 1 h 06 min 35 s |
| Material de apoio | Nenhum | PDF de 3,8 MB, com 59 slides |

**Processamento local deste app** (Chrome 159 em Linux, com respostas da IA simuladas)

| Etapa | Gravação A | Gravação B |
|---|---:|---:|
| Telas: encontrar, capturar e recortar | 48 s | 1 min 06 s |
| Pausas do áudio | 22 s | 15 s |
| Conversão do áudio, 2 partes | 36 s | 28 s |
| Recortes para conferir quem fala | 11 s | 12 s |
| **Total local** | **1 min 57 s** | **2 min 01 s** |
| Telas distintas / recortadas sem a interface | 44 / 41 | 34 / 23 |

**Execução completa, com o modelo real** (Gravação C, chave gratuita, raciocínio alto)

Vídeo MP4 de 670 MB, com 7 h 07 min 04 s e resolução de 640 × 360, sem material de apoio, em um computador com Windows.

| Etapa | Modelo | Pedidos | Tempo | Entrada | Resposta | Raciocínio |
|---|---|---:|---:|---:|---:|---:|
| Disponibilidade do modelo | Hydrogen e Helium | 4 | 2 min 04 s | 156 | 8 | 152 |
| Transcrição, 10 partes | Gemini 4 Hydrogen | 10 | 57 min 59 s | 1.288.420 | 98.723 | 141.131 |
| Nomes de quem fala | Gemini 4 Hydrogen | 1 | 2 min 43 s | 2.452 | 322 | 1.123 |
| Textos do resumo | Gemini 4 Hydrogen | 1 | 5 min 00 s | 84.598 | 14.522 | 12.415 |
| Fichas de 60 figuras | Gemini 4 Hydrogen | 1 | 2 min 41 s | 153.153 | 8.621 | 25.398 |
| Fichas de 93 figuras | Gemini Helium | 3 | 4 min 03 s | 395.334 | 13.864 | 33.846 |
| Pedidos com erro | Gemini 4 Hydrogen | 8 | 33 min 04 s | 0 | 0 | 0 |
| Processamento no computador | nenhum | 0 | 19 min 28 s | 0 | 0 | 0 |
| **Total registrado pelo app** | | **28** | **2 h 16 min 52 s** | **1.924.113** | **136.060** | **214.065** |

As colunas Entrada, Resposta e Raciocínio estão em tokens.

* **Total:** inclui esperas e envios.
* **Erros:** seis de modelo sobrecarregado (503) e dois de cota (429). Um pedido ficou 20 min 10 s sem resposta antes de falhar; foi o que motivou o limite de 10 minutos sem dados. Um terceiro erro de cota, de 123 s, não entrou na tabela.
* **Paradas:** a cota diária interrompeu a execução. O teste terminou com uma cópia do app no Gemini Helium. **A troca automática foi criada depois** e, até agora, foi testada só com respostas simuladas.
* **Repetições:** aquela versão refazia as telas (130 a 149 s cada vez) e as pausas (94 e 96 s) a cada retomada. Esta as guarda.
* **Resultado:** 556 falas, 384 telas encontradas e 153 figuras.

---

### 12. Licenças

O app tem licença MIT: você pode usar, copiar, modificar e distribuir, mantendo o aviso de licença. As bibliotecas incluídas no HTML têm licenças próprias. Todas estão em `LICENSES.txt`. **Se redistribuir o app, envie esse arquivo junto.**
