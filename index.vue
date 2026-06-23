<template>
  <div class="container">
    <div class="header">
      <div class="back-btn" @click="goBack">
        <span class="back-icon">←</span>
      </div>
      <span class="header-title">听力资源</span>
      <div class="placeholder"></div>
    </div>
    
    <div class="level-tabs">
      <div 
        class="tab-item" 
        :class="{ active: activeLevel === 'A1' }"
        @click="activeLevel = 'A1'"
      >
        <span class="tab-text">A1慢速短句</span>
      </div>
      <div 
        class="tab-item" 
        :class="{ active: activeLevel === 'A2' }"
        @click="activeLevel = 'A2'"
      >
        <span class="tab-text">A2短对话</span>
      </div>
    </div>
    
    <div class="listening-list">
      <div class="listening-item" v-for="item in currentListening" :key="item.id">
        <div class="listening-card">
          <div class="listening-header">
            <span class="listening-title">{{ item.title }}</span>
            <span class="listening-tag" :class="item.level.toLowerCase()">{{ item.level }}</span>
          </div>
          <div class="listening-desc">
            <span class="desc-text">{{ item.description }}</span>
          </div>
          <div class="player">
            <div class="play-btn" @click="togglePlay(item)">
              <span class="play-icon">{{ getPlayIcon(item.id) }}</span>
            </div>
            <div class="progress-bar" @click="seekAudio($event, item)">
              <div class="progress-fill" :style="{ width: getProgress(item.id) + '%' }"></div>
              <div class="progress-thumb" :style="{ left: getProgress(item.id) + '%' }"></div>
            </div>
            <div class="time-display">
              <span class="time-text">{{ formatTime(getCurrentTime(item.id)) }} / {{ formatTime(item.duration) }}</span>
            </div>
          </div>
          <div class="player-actions">
            <div class="action-btn" @click="restartAudio(item)">
              <span class="action-icon">↺</span>
              <span class="action-text">重播</span>
            </div>
            <div class="action-btn" @click="pauseAudio(item)">
              <span class="action-icon">⏸</span>
              <span class="action-text">暂停</span>
            </div>
            <div class="action-btn view-text-btn" @click="openTextModal(item)">
              <span class="action-icon">📝</span>
              <span class="action-text">查看原文</span>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="modal-overlay" v-if="showTextModal" @click="closeTextModal">
      <div class="text-modal" @click.stop>
        <div class="modal-header">
          <span class="modal-title">{{ selectedItem?.title }}</span>
          <div class="modal-close" @click="closeTextModal">
            <span class="close-icon">✕</span>
          </div>
        </div>
        <div class="modal-content">
          <div class="dialog-content" v-if="selectedItem">
            <div class="dialog-text">
              <div class="german-text">
                <span class="text-label">德语原文</span>
                <p>{{ selectedItem.germanText }}</p>
              </div>
              <div class="chinese-text">
                <span class="text-label">中文翻译</span>
                <p>{{ selectedItem.chineseText }}</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()
const activeLevel = ref<'A1' | 'A2'>('A1')
const showTextModal = ref(false)
const selectedItem = ref<ListeningItem | null>(null)

interface ListeningItem {
  id: number
  title: string
  level: 'A1' | 'A2'
  description: string
  duration: number
  audioUrl: string
  germanText: string
  chineseText: string
}

const a1Listening: ListeningItem[] = [
  { 
    id: 1, 
    title: '问候语', 
    level: 'A1', 
    description: '学习日常问候语的表达方式', 
    duration: 120,
    audioUrl: '',
    germanText: 'A: Guten Morgen! Wie geht es dir heute? Hast du gut geschlafen?\nB: Guten Morgen! Mir geht es ausgezeichnet, danke für die Frage. Ich habe sehr gut geschlafen, und wie läuft dein Tag bis jetzt?\nA: Alles gut bei mir. Ich bin heute nicht müde und möchte später spazieren gehen. Hast du am Nachmittag Zeit?\nB: Leider nicht, ich muss Deutsch lernen. Wir treffen uns morgen wieder, okay?\nA: Gerne! Tschüss und einen schönen Tag!\nB: Auf Wiedersehen!',
    chineseText: 'A: 早上好！你今天过得怎么样？睡得好吗？\nB: 早上好！我非常好，谢谢你关心。我睡得很棒，你今天过得如何？\nA: 我一切都好，今天不困，打算待会儿去散步。你下午有空吗？\nB: 可惜没空，我要学德语。我们明天再见好吗？\nA: 好的！再见，祝你度过美好的一天！\nB: 再见！'
  },
  { 
    id: 2, 
    title: '自我介绍', 
    level: 'A1', 
    description: '练习用德语进行简单的自我介绍', 
    duration: 180,
    audioUrl: '',
    germanText: 'Hallo zusammen, ich heiße Han Wanli. Mein Nachname ist Han, der Vorname ist Wanli. Ich bin Studentin und lerne zurzeit Deutsch auf dem Niveau A1. Ich komme aus Shenzhen in China und wohne dort mit meiner Familie. Ich habe einige kleine Hobbys, zum Beispiel Handarbeiten und Lesen. Ich übe jeden Tag deutsche Sätze, weil ich die deutsche Sprache mag und später einfache Gespräche mit Ausländern führen möchte. Ich bin geduldig bei dem Lernen und hoffe, dass ich bald mehr Fortschritte machen kann.',
    chineseText: '大家好，我叫韩宛利，姓韩名宛利。我是一名学生，目前在学习 A1 级别德语。我来自中国深圳，和家人居住在那里。我有一些小爱好，比如手工和阅读。我每天练习德语句子，因为我喜欢德语，日后想要和外国人进行简单对话。我学习很有耐心，希望不久之后能取得更多进步。'
  },
  { 
    id: 3, 
    title: '购物对话', 
    level: 'A1', 
    description: '在商店购物时的常用对话', 
    duration: 150,
    audioUrl: '',
    germanText: 'Verkäuferin: Guten Tag! Herzlich willkommen! Kann ich Ihnen irgendwie helfen?\nKunde: Guten Tag! Ich brauche frisches Obst, Brot und eine Flasche Wasser. Wo befinden sich diese Sachen bitte?\nVerkäuferin: Das Brot ist an der Backtheke links, das Wasser steht im Kühlregal hinten und das Obst ist rechts am Stand. Möchten Sie noch weitere Produkte kaufen?\nKunde: Ja, ich nehme noch eine Tafel Schokolade dazu. Können Sie mir sagen, wie viel alles zusammen kostet?\nVerkäuferin: Insgesamt kostet es 8 Euro. Sie können bar oder mit Karte bezahlen.\nKunde: Ich zahle bar, hier ist das Geld. Vielen Dank!\nVerkäuferin: Gerne geschehen! Hier ist Ihre Ware, auf Wiedersehen!',
    chineseText: '售货员：您好！欢迎光临！我能为您效劳吗？\n顾客：您好！我需要新鲜水果、面包和一瓶水，请问这些商品在哪里？\n售货员：面包在左边烘焙柜台，水在后方冷藏货架，水果在右侧摊位。您还需要购买其他东西吗？\n顾客：是的，我再加一块巧克力。请问全部一共多少钱？\n售货员：一共 8 欧元，您可以现金或刷卡支付。\n顾客：我付现金，给您钱。非常感谢！\n售货员：不客气！这是您的商品，再见！'
  },
  { 
    id: 4, 
    title: '问路指引', 
    level: 'A1', 
    description: '询问和指引方向的表达', 
    duration: 200,
    audioUrl: '',
    germanText: 'A: Entschuldigen Sie bitte, ich bin hier fremd und habe mich verlaufen. Können Sie mir sagen, wie ich zur Sprachschule komme?\nB: Natürlich, kein Problem. Gehen Sie diese Straße geradeaus bis zur ersten Kreuzung, dann biegen Sie links ab. Danach gehen Sie noch ungefähr 100 Meter weiter.\nA: Ist die Schule auf der linken oder rechten Seite? Muss ich mit dem Bus fahren?\nB: Sie befindet sich auf der rechten Seite, man erkennt sie an einem gelben Schild. Der Fußweg dauert nur etwa 8 Minuten, ein Bus ist nicht nötig.\nA: Vielen Dank für Ihre hilfreiche Erklärung!\nB: Gerne! Viel Erfolg!',
    chineseText: 'A: 打扰一下，我刚来这里迷路了，您能告诉我怎么去语言学校吗？\nB: 当然没问题。沿着这条街直走到第一个十字路口，然后左转，再往前走大约 100 米。\nA: 学校在左边还是右边？我需要坐公交吗？\nB: 学校在道路右侧，有黄色标牌很好辨认。步行只需要 8 分钟左右，不需要坐公交。\nA: 非常感谢您贴心的讲解！\nB: 不客气，一路顺利！'
  },
  { 
    id: 5, 
    title: '数字与时间', 
    level: 'A1', 
    description: '学习德语数字和时间表达', 
    duration: 160,
    audioUrl: '',
    germanText: 'A: Hallo, sag mal bitte, wie spät ist es jetzt? Mein Deutschkurs fängt um vierzehn Uhr an.\nB: Es ist jetzt dreizehn Uhr dreißig, also halb zwei. Du hast noch dreißig Minuten Zeit. Wie viele Schüler sind in deinem Kurs?\nA: Insgesamt sind es 17 Personen, 9 Mädchen und 8 Jungen. Der Kurs dauert zwei Stunden bis sechzehn Uhr.\nB: Danach kaufst du doch ein paar Lebensmittel ein, oder?\nA: Ja, ich kaufe 5 Brötchen und 2 Flaschen Saft im Laden.',
    chineseText: 'A: 你好，请问现在几点了？我的德语课下午两点开始。\nB: 现在是 13 点 30 分，也就是两点半，你还有三十分钟。你的班里一共有多少学生？\nA: 总共有 17 个人，9 名女生 8 名男生，课程持续两小时到 16 点结束。\nB: 课后你要去买点食材对吧？\nA: 对，我要在小店买 5 个小面包和 2 瓶果汁。'
  },
  { 
    id: 6, 
    title: '家庭介绍', 
    level: 'A1', 
    description: '介绍家庭成员和关系', 
    duration: 140,
    audioUrl: '',
    germanText: 'A: Hast du eine große Familie? Wer wohnt bei dir zu Hause?\nB: Meine Familie ist klein, wir sind insgesamt vier Personen: mein Vater, meine Mutter, meine Schwester und ich.\nA: Was machen deine Eltern beruflich? Wie alt ist deine Schwester?\nB: Mein Vater arbeitet in einem Büro, meine Mutter ist Hausfrau. Meine Schwester ist zehn Jahre alt und besucht die Grundschule.\nA: Verbringt ihr am Wochenende viel Zeit zusammen?\nB: Auf jeden Fall! Wir essen gemeinsam zu Mittag, machen Ausflüge oder schauen Filme zu Hause. Wir haben immer viel Spaß.',
    chineseText: 'A: 你的家庭规模大吗？都有谁和你同住？\nB: 我的家庭不大，一共四口人：爸爸、妈妈、妹妹和我。\nA: 你的父母是什么职业？你的妹妹几岁？\nB: 爸爸在办公室工作，妈妈是家庭主妇，妹妹十岁，在上小学。\nA: 你们周末经常一起度过吗？\nB: 当然！我们一起吃午饭、外出游玩或者在家看电影，总是过得很开心。'
  }
]

const a2Listening: ListeningItem[] = [
  { 
    id: 7, 
    title: '餐厅点餐', 
    level: 'A2', 
    description: '在餐厅点餐和用餐的完整对话', 
    duration: 240,
    audioUrl: '',
    germanText: 'Kellner: Guten Abend! Herzlich willkommen in unserem Restaurant. Hier ist die Speisekarte. Möchten Sie zuerst ein Getränk bestellen?\nGast: Guten Abend! Danke. Ich möchte zuerst ein Glas Apfelsaft haben, meine Freundin nimmt eine Tasse schwarzen Kaffee ohne Zucker.\nKellner: Gerne. Was möchten Sie zum Essen wählen? Wir haben heute frische Suppe, Steak mit Kartoffeln und vegetarische Pasta.\nGast: Ich nehme die Tomatensuppe und die Pasta mit Gemüse. Meine Freundin wählt das Rindersteak mit Salat.\nKellner: Alles klar. Möchten Sie ein Dessert nach dem Essen? Wir haben Kuchen und Eis.\nGast: Später überlegen wir uns das noch. Wie lange dauert die Zubereitung ungefähr?\nKellner: Etwa 20 Minuten. Ich bringe Ihre Getränke sofort.\nGast: Vielen Dank!',
    chineseText: '服务员：晚上好！欢迎光临本店，这是菜单。您需要先点饮品吗？\n客人：晚上好，谢谢。我先要一杯苹果汁，我的朋友要一杯无糖黑咖啡。\n服务员：好的。您正餐想选什么？今日例汤、土豆牛排、素意面都是特色。\n客人：我点番茄汤配蔬菜意面，我朋友要牛排配沙拉。\n服务员：明白了，餐后需要甜点吗？本店有蛋糕和冰淇淋。\n客人：我们稍后再决定，餐品大概需要多久做好？\n服务员：大约20分钟，我马上给您上饮品。\n客人：非常感谢！'
  },
  { 
    id: 8, 
    title: '预约看病', 
    level: 'A2', 
    description: '预约医生和描述症状的对话', 
    duration: 300,
    audioUrl: '',
    germanText: 'Arzthelferin: Guten Tag, Praxis Dr. Müller, was kann ich für Sie tun?\nPatientin: Hallo, ich möchte bitte einen Termin beim Arzt vereinbaren. Ich fühle mich seit drei Tagen nicht gut.\nArzthelferin: Was sind denn Ihre Beschwerden genau? Haben Sie Fieber, Kopfschmerzen oder Husten?\nPatientin: Ich habe starke Kopfschmerzen, leichten Husten und mir ist oft schwindelig. Am Wochenende habe ich hohes Fieber gehabt.\nArzthelferin: Verstehe. Der Arzt ist morgen Vormittag frei. Passt morgen um zehn Uhr zu Ihnen?\nPatientin: Tut mir leid, da habe ich Unterricht. Ist am Nachmittag ein Termin möglich? Zum Beispiel halb drei?\nArzthelferin: Halb drei ist verfügbar. Bringen Sie bitte Ihre Versichertenkarte mit.\nPatientin: Perfekt, vielen Dank für Ihre Hilfe! Auf Wiedersehen!',
    chineseText: '医护助理：您好，这里是穆勒医生诊所，请问有什么可以帮您？\n患者：您好，我想预约就诊，我身体不舒服已经三天了。\n医护助理：具体是什么症状？发烧、头疼还是咳嗽？\n患者：我头疼严重、轻微咳嗽，经常头晕，周末还发了高烧。\n医护助理：了解了，医生明天上午有空，上午十点您方便吗？\n患者：抱歉，那个时间我上课，下午三点半可以预约吗？\n医护助理：三点半有空，请就诊时带上医保卡。\n患者：太好了，十分感谢，再见！'
  },
  { 
    id: 9, 
    title: '旅行咨询', 
    level: 'A2', 
    description: '询问旅行信息和预订服务的对话', 
    duration: 280,
    audioUrl: '',
    germanText: 'Mitarbeiterin Reisebüro: Guten Tag! Herzlich willkommen. Planen Sie eine Reise ins Ausland?\nKunde: Ja, ich möchte im nächsten Monat für eine Woche nach Deutschland reisen. Brauche ich ein Hotel und Zugtickets zu buchen.\nMitarbeiterin: Wollen Sie in einer Großstadt wohnen oder eher in einer ruhigen Kleinstadt? Wir haben günstige Angebote in München.\nKunde: München ist gut. Ich brauche ein Einzelzimmer mit Frühstück im Stadtzentrum. Wie viel kostet das pro Nacht?\nMitarbeiterin: Das Zimmer kostet 65 Euro pro Nacht. Dazu können wir Zugtickets von München nach Nürnberg buchen.\nKunde: Super! Außerdem möchte ich wissen, welche Sehenswürdigkeiten man unbedingt besichtigen muss.\nMitarbeiterin: Ich gebe Ihnen einen Reiseführer mit allen Tipps. Soll ich die Reservierung sofort bestätigen?\nKunde: Ja bitte, ich zahle per Bankkarte.',
    chineseText: '旅行社员工：您好，欢迎光临，您计划出境旅行吗？\n顾客：是的，我下个月想去德国旅行一周，需要预订酒店和火车票。\n员工：您想住在大城市还是安静小镇？慕尼黑有高性价比套餐。\n顾客：慕尼黑可以，我需要市中心含早餐单人房，一晚价格是多少？\n员工：房间65欧一晚，我们可以帮您订慕尼黑前往纽伦堡的火车票。\n顾客：太棒了，另外我想了解当地必去景点。\n员工：我给您一份景点指南，需要我立刻确认预订吗？\n顾客：麻烦了，我刷卡付款。'
  },
  { 
    id: 10, 
    title: '电话沟通', 
    level: 'A2', 
    description: '学习电话交流常用表达', 
    duration: 220,
    audioUrl: '',
    germanText: 'Anrufer: Hallo, ist das Frau Schmidt? Ich bin Li Wanli, eine neue Kollegin.\nAngerufene: Hallo, ja, hier ist Schmidt. Schön, von Ihnen zu hören! Was gibt es denn?\nAnrufer: Ich wollte fragen, wann morgen die Arbeitsbesprechung stattfindet und wo genau sie ist.\nAngerufene: Die Besprechung beginnt um neun Uhr im zweiten Stock, Raum 205. Bringen Sie bitte Ihre Notizen mit.\nAnrufer: Alles klar, habe ich verstanden. Darf ich Sie morgen noch einmal anrufen, falls ich Fragen habe?\nAngerufene: Gerne, ich bin den ganzen Vormittag erreichbar. Soll ich Ihnen die Infos per E-Mail senden?\nAnrufer: Das wäre sehr hilfreich, meine E-Mail-Adresse sende ich Ihnen gleich zu. Vielen Dank und tschüss!\nAngerufene: Gerne geschehen, auf Wiederhören!',
    chineseText: '来电者：您好，是施密特女士吗？我是新同事韩宛利。\n接听方：您好，我就是施密特，很高兴接到您的电话，请问有什么事？\n来电者：我想咨询一下明天工作会议的时间和具体地点。\n接听方：会议上午九点在二楼205会议室开始，请携带笔记。\n来电者：明白了，如果我有疑问明天可以再次致电您吗？\n接听方：当然可以，我上午全程在线，需要我把信息发您邮箱吗？\n来电者：太贴心了，我稍后发邮箱地址给您，感谢，再见！\n接听方：不客气，通话再见！'
  },
  { 
    id: 11, 
    title: '日常闲聊', 
    level: 'A2', 
    description: '朋友间的日常对话练习', 
    duration: 260,
    audioUrl: '',
    germanText: 'A: Hallo Lisa, lange nicht gesehen! Wie war dein Wochenende?\nB: Hallo! Mein Wochenende war wirklich schön. Ich bin mit meiner Familie ins Gebirge gefahren und habe viel gewandert. Und du?\nA: Ich bin zu Hause geblieben, habe Deutsch geübt und ein paar Filme gesehen. Leider war das Wetter am Samstag sehr schlecht.\nB: Wir hatten dagegen tolles Wetter. Übst du immer noch jeden Tag Deutsch? Hast du schon Fortschritte gemacht?\nA: Ja, ich übe täglich Dialoge und höre deutsche Hörtexte. Manche Sätze fallen mir jetzt nicht mehr schwer. Hast du nächste Woche Zeit? Wir könnten zusammen einen Kaffee trinken.\nB: Am Freitag Nachmittag bin ich frei, das wäre prima! Wir können dann zusammen Deutsch sprechen.\nA: Perfekt! Dann treffen wir uns um halb drei im Stadtcafé.\nB: Gerne, bis Freitag!',
    chineseText: 'A：你好莉萨，好久不见，周末过得怎么样？\nB：你好！我的周末很惬意，我和家人去山里徒步了，你呢？\nA：我宅在家练习德语、看电影，可惜周六天气很差。\nB：我们那边天气很好。你还在每日学德语吗？有没有进步？\nA：是的，我每天练对话、听德语听力，很多句子现在不难了。你下周有空吗？我们可以一起喝咖啡。\nB：周五下午我有空，太棒了，我们还可以一起练德语。\nA：敲定啦，下午两点半在市中心咖啡馆碰面。\nB：好的，周五见！'
  },
  { 
    id: 12, 
    title: '工作面试', 
    level: 'A2', 
    description: '简单的工作面试对话场景', 
    duration: 320,
    audioUrl: '',
    germanText: '',
    chineseText: ''
  }
]

const currentListening = computed(() => {
  return activeLevel.value === 'A1' ? a1Listening : a2Listening
})

const audioStates = ref<Map<number, { 
  audio: HTMLAudioElement | null 
  isPlaying: boolean 
  currentTime: number 
  progress: number 
}>>(new Map())

const getAudioState = (id: number) => {
  if (!audioStates.value.has(id)) {
    audioStates.value.set(id, {
      audio: null,
      isPlaying: false,
      currentTime: 0,
      progress: 0
    })
  }
  return audioStates.value.get(id)!
}

const getPlayIcon = (id: number) => {
  return getAudioState(id).isPlaying ? '⏸' : '▶'
}

const getCurrentTime = (id: number) => {
  return getAudioState(id).currentTime
}

const getProgress = (id: number) => {
  return getAudioState(id).progress
}

const formatTime = (seconds: number) => {
  const mins = Math.floor(seconds / 60)
  const secs = Math.floor(seconds % 60)
  return `${mins}:${secs.toString().padStart(2, '0')}`
}

const goBack = () => {
  router.back()
}

const togglePlay = (item: ListeningItem) => {
  const state = getAudioState(item.id)
  
  if (state.isPlaying) {
    stopAudio(item.id)
  } else {
    playAudio(item)
  }
}

const playAudio = (item: ListeningItem) => {
  const state = getAudioState(item.id)
  
  if (item.germanText && !item.audioUrl) {
    try {
      const utterance = new SpeechSynthesisUtterance(item.germanText)
      utterance.lang = 'de-DE'
      utterance.rate = 0.7
      utterance.pitch = 1
      utterance.volume = 1
      
      utterance.onend = () => {
        state.isPlaying = false
        state.currentTime = 0
        state.progress = 0
      }
      
      utterance.onerror = () => {
        state.isPlaying = false
      }
      
      window.speechSynthesis.speak(utterance)
      state.isPlaying = true
      
      const interval = setInterval(() => {
        if (!state.isPlaying) {
          clearInterval(interval)
          return
        }
        state.currentTime += 1
        state.progress = (state.currentTime / item.duration) * 100
        if (state.currentTime >= item.duration) {
          clearInterval(interval)
          state.isPlaying = false
          state.currentTime = 0
          state.progress = 0
        }
      }, 1000)
    } catch {
      state.isPlaying = false
    }
  } else if (item.audioUrl) {
    if (!state.audio) {
      state.audio = new Audio(item.audioUrl)
      state.audio.addEventListener('timeupdate', () => {
        if (state.audio) {
          state.currentTime = state.audio.currentTime
          state.progress = (state.audio.currentTime / state.audio.duration) * 100
        }
      })
      state.audio.addEventListener('ended', () => {
        state.isPlaying = false
        state.currentTime = 0
        state.progress = 0
      })
    }
    
    state.audio.play()
    state.isPlaying = true
  }
}

const stopAudio = (id: number) => {
  const state = getAudioState(id)
  
  if (state.audio) {
    state.audio.pause()
    state.audio.currentTime = 0
  }
  
  window.speechSynthesis.cancel()
  
  state.isPlaying = false
  state.currentTime = 0
  state.progress = 0
}

const pauseAudio = (item: ListeningItem) => {
  const state = getAudioState(item.id)
  
  if (state.audio && state.isPlaying) {
    state.audio.pause()
    state.isPlaying = false
  } else if (state.isPlaying) {
    window.speechSynthesis.pause()
    state.isPlaying = false
  }
}

const restartAudio = (item: ListeningItem) => {
  stopAudio(item.id)
  playAudio(item)
}

const seekAudio = (event: MouseEvent, item: ListeningItem) => {
  const state = getAudioState(item.id)
  const target = event.currentTarget as HTMLElement
  const rect = target.getBoundingClientRect()
  const percent = (event.clientX - rect.left) / rect.width
  
  if (state.audio) {
    state.audio.currentTime = percent * item.duration
    state.currentTime = state.audio.currentTime
    state.progress = percent * 100
  }
}

const openTextModal = (item: ListeningItem) => {
  selectedItem.value = item
  showTextModal.value = true
}

const closeTextModal = () => {
  showTextModal.value = false
  selectedItem.value = null
}
</script>

<style lang="scss" scoped>
.container {
  min-height: 100vh;
  background: #F5F3EF;
}

.header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 60px 30px 24px;
  background: #000000;
}

.back-btn {
  width: 60px;
  height: 60px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  
  &:hover {
    opacity: 0.7;
  }
}

.back-icon {
  font-size: 40px;
  color: #fff;
}

.header-title {
  font-size: 34px;
  font-weight: 600;
  color: #fff;
}

.placeholder {
  width: 60px;
}

.level-tabs {
  display: flex;
  padding: 20px;
  gap: 20px;
  background: #fff;
}

.tab-item {
  flex: 1;
  padding: 20px;
  border-radius: 16px;
  background: #f5f5f5;
  text-align: center;
  cursor: pointer;
  
  &.active {
    background: #DD0000;
    
    .tab-text {
      color: #fff;
    }
  }
  
  &:hover {
    transform: scale(0.98);
  }
}

.tab-text {
  font-size: 28px;
  font-weight: 500;
  color: #333;
}

.listening-list {
  padding: 20px;
}

.listening-item {
  margin-bottom: 20px;
}

.listening-card {
  background: #fff;
  border-radius: 24px;
  padding: 30px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.05);
}

.listening-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
}

.listening-title {
  font-size: 32px;
  font-weight: 600;
  color: #333;
}

.listening-tag {
  font-size: 22px;
  color: #fff;
  background: #DD0000;
  padding: 8px 16px;
  border-radius: 12px;
  
  &.a1 {
    background: #DD0000;
  }
  
  &.a2 {
    background: #FFCC00;
    color: #000;
  }
}

.listening-desc {
  margin-bottom: 24px;
}

.desc-text {
  font-size: 26px;
  color: #666;
}

.player {
  display: flex;
  align-items: center;
  gap: 16px;
  margin-bottom: 20px;
}

.play-btn {
  width: 64px;
  height: 64px;
  background: #DD0000;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  flex-shrink: 0;
  
  &:hover {
    transform: scale(0.95);
  }
}

.play-icon {
  font-size: 28px;
  color: #fff;
}

.progress-bar {
  flex: 1;
  height: 8px;
  background: #eee;
  border-radius: 4px;
  position: relative;
  cursor: pointer;
}

.progress-fill {
  height: 100%;
  background: #DD0000;
  border-radius: 4px;
  transition: width 0.1s linear;
}

.progress-thumb {
  position: absolute;
  top: 50%;
  width: 16px;
  height: 16px;
  background: #DD0000;
  border-radius: 50%;
  transform: translate(-50%, -50%);
  transition: left 0.1s linear;
}

.time-display {
  width: 120px;
  text-align: right;
}

.time-text {
  font-size: 22px;
  color: #999;
}

.player-actions {
  display: flex;
  gap: 24px;
}

.action-btn {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 12px 24px;
  background: #fafafa;
  border-radius: 20px;
  cursor: pointer;
  
  &:hover {
    background: #f0f0f0;
  }
  
  &.view-text-btn {
    background: #E8F5E9;
    
    .action-text {
      color: #2E7D32;
    }
  }
}

.action-icon {
  font-size: 24px;
  color: #DD0000;
  
  .view-text-btn & {
    color: #2E7D32;
  }
}

.action-text {
  font-size: 22px;
  color: #666;
}

.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.text-modal {
  width: 90%;
  max-width: 800px;
  max-height: 80vh;
  background: #fff;
  border-radius: 24px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 24px 30px;
  background: #DD0000;
}

.modal-title {
  font-size: 32px;
  font-weight: 600;
  color: #fff;
}

.modal-close {
  width: 48px;
  height: 48px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  
  &:hover {
    opacity: 0.7;
  }
}

.close-icon {
  font-size: 32px;
  color: #fff;
}

.modal-content {
  padding: 30px;
  overflow-y: auto;
  max-height: calc(80vh - 80px);
}

.dialog-content {
  display: flex;
  flex-direction: column;
  gap: 30px;
}

.dialog-text {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.german-text,
.chinese-text {
  background: #f8f9fa;
  border-radius: 16px;
  padding: 24px;
}

.text-label {
  display: block;
  font-size: 24px;
  font-weight: 600;
  color: #DD0000;
  margin-bottom: 16px;
}

.german-text p {
  font-size: 28px;
  line-height: 1.8;
  color: #333;
  white-space: pre-wrap;
}

.chinese-text p {
  font-size: 26px;
  line-height: 1.8;
  color: #666;
  white-space: pre-wrap;
}
</style>
