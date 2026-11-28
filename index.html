import React, { useState, useEffect, useRef, useCallback } from 'react';

// ==========================================
// 1. 型定義 (Types)
// ==========================================
type ClassType = 'swordsman' | 'mage' | 'spellblade';
type Rarity = 'Common' | 'Magic' | 'Rare' | 'Epic' | 'Legendary';
type SlotType = 'weapon' | 'armor' | 'head' | 'accessory';
type StageId = 'forest' | 'valley' | 'castle';

type PixelIconName =
  | 'gold'
  | 'crystal'
  | 'stone'
  | 'potion'
  | 'trophy'
  | 'skull'
  | 'heart'
  | 'sword'
  | 'shield'
  | 'wand'
  | 'spellblade'
  | 'clock'
  | 'star'
  | 'scroll'
  | 'anvil'
  | 'bag'
  | 'play'
  | 'crown'
  | 'ring'
  | 'ice'
  | 'flame'
  | 'lightning'
  | 'heal_spark'
  | 'boots';

interface Affix {
  stat: 'atk' | 'mag' | 'hp' | 'crit' | 'cdr' | 'lifesteal' | 'goldBonus';
  label: string;
  value: number;
  isPercent?: boolean;
}

interface Equipment {
  id: string;
  name: string;
  slot: SlotType;
  icon: PixelIconName;
  rarity: Rarity;
  level: number;
  plus: number;
  baseStat: { stat: 'atk' | 'mag' | 'hp'; value: number };
  affixes: Affix[];
  legendaryEffect?: string;
}

interface SkillDef {
  id: string;
  name: string;
  type: 'phys' | 'mag' | 'hybrid' | 'buff';
  synergy?: ClassType;
  cd: number;
  power: number;
  desc: string;
  unlockCost: number;
  color: string;
  icon: PixelIconName;
}

interface Achievement {
  id: string;
  title: string;
  desc: string;
  target: number;
  statKey: 'totalKills' | 'maxWave' | 'legendariesFound' | 'totalGold';
  rewardCrystal: number;
  rewardGold: number;
}

interface SaveData {
  gold: number;
  crystals: number;
  stones: number;
  selectedClass: ClassType;
  selectedStage: StageId;
  upgrades: {
    hp: number;
    atk: number;
    mag: number;
    potion: number;
    dropRate: number;
  };
  unlockedSkills: string[];
  equippedSkills: string[];
  equipped: Record<SlotType, Equipment | null>;
  inventory: Equipment[];
  claimedAchievements: string[];
  stats: {
    totalKills: number;
    maxWave: number;
    legendariesFound: number;
    totalGold: number;
  };
}

interface FloatingText {
  id: number;
  x: number;
  y: number;
  text: string;
  color: string;
  vy: number;
  life: number;
  isCrit?: boolean;
}

interface Particle {
  x: number;
  y: number;
  vx: number;
  vy: number;
  size: number;
  color: string;
  life: number;
  maxLife: number;
}

interface Projectile {
  x: number;
  y: number;
  vx: number;
  color: string;
  size: number;
  damage: number;
  isCrit: boolean;
  type: 'slash' | 'ice' | 'lance' | 'meteor';
}

interface Enemy {
  name: string;
  type: 'slime' | 'goblin' | 'skeleton' | 'wolf' | 'boss';
  x: number;
  y: number;
  hp: number;
  maxHp: number;
  atk: number;
  attackTimer: number;
  attackInterval: number;
  xp: number;
  gold: number;
  isBoss: boolean;
  hitFlash: number;
  slowTimer: number;
}

interface RoguelikeChoice {
  id: string;
  title: string;
  desc: string;
  icon: PixelIconName;
  apply: (state: any) => void;
}

// ==========================================
// 2. カスタム12x12ドット絵アイコン描画コンポーネント
// ==========================================
const ICON_PALETTE: Record<string, string> = {
  '.': 'transparent',
  K: '#0f172a', // 濃紺輪郭
  W: '#ffffff', // 白
  S: '#cbd5e1', // 銀・灰
  D: '#64748b', // 暗灰
  Y: '#facc15', // 金・黄
  O: '#f97316', // 橙
  B: '#38bdf8', // 水色・氷
  C: '#0284c7', // 濃青
  P: '#c084fc', // 薄紫
  V: '#7e22ce', // 濃紫
  R: '#ef4444', // 赤
  M: '#991b1b', // 暗赤
  G: '#4ade80', // 緑
  E: '#15803d', // 濃緑
  N: '#b45309', // 茶・木
};

const PIXEL_ICONS: Record<PixelIconName, string[]> = {
  gold: [
    '....YYYY....',
    '..YYYYYYYY..',
    '.YYYYWWYYYY.',
    '.YYYWWWWYYY.',
    'YYYYWYYWYYYY',
    'YYYYWYYWYYYY',
    'YYYYWYYWYYYY',
    'YYYYWYYWYYYY',
    '.YYYWWWWYYY.',
    '.YYYYWWYYYY.',
    '..YYYYYYYY..',
    '....OOOO....',
  ],
  crystal: [
    '.....BB.....',
    '....BWWB....',
    '...BWWWWB...',
    '..BBWWWWBB..',
    '.BBBWWWWBBB.',
    '.BBBBCCBBBB.',
    '.BBBBCCBBBB.',
    '..BBBCCBBB..',
    '...BBCCBB...',
    '....BCCB....',
    '.....CC.....',
    '............',
  ],
  stone: [
    '....DDDD....',
    '..DDSSSSDD..',
    '.DSSOOWWSSD.',
    '.DSOOWWWOSD.',
    'DSOOWWWWOOSD',
    'DSOOOOOOOOSD',
    'DSOORRRROOSD',
    '.DSORRRROSD.',
    '.DSSRROOSSD.',
    '..DDSSSSDD..',
    '....DDDD....',
    '............',
  ],
  potion: [
    '....NNNN....',
    '....NNNN....',
    '.....SS.....',
    '...SSSSSS...',
    '..SRRRRRRS..',
    '.SRWWRRRRRS.',
    '.SRWRRRRRRS.',
    '.SRRRRRRRRS.',
    '.SRRRRRRRRS.',
    '..SRRRRRRS..',
    '...SSSSSS...',
    '............',
  ],
  trophy: [
    '..YYYYYYYY..',
    '.YYYYWWYYYY.',
    'YYYYWWWWYYYY',
    'YY.YYYYYY.YY',
    'YY.YYYYYY.YY',
    '.Y..YYYY..Y.',
    '....YYYY....',
    '.....YY.....',
    '.....YY.....',
    '....YYYY....',
    '..OOOOOOOO..',
    '............',
  ],
  skull: [
    '...WWWWWW...',
    '..WWWWWWWW..',
    '.WWWWWWWWWW.',
    '.WWKKWWKKWW.',
    '.WWKKWWKKWW.',
    '.WWWWWWWWWW.',
    '..WWWWWWWW..',
    '...WWKKWW...',
    '...WWWWWW...',
    '....W.W.W...',
    '....W.W.W...',
    '............',
  ],
  heart: [
    '............',
    '..RR....RR..',
    '.RRRR..RRRR.',
    'RRWWRRRRRRRR',
    'RRWRRRRRRRRR',
    'RRRRRRRRRRRR',
    '.RRRRRRRRRR.',
    '..RRRRRRRR..',
    '...RRRRRR...',
    '....RRRR....',
    '.....RR.....',
    '............',
  ],
  sword: [
    '.........WW.',
    '........WWS.',
    '.......WWSD.',
    '......WWSD..',
    '.....WWSD...',
    '..YYWWSD....',
    '...YYYD.....',
    '..NYYY......',
    '.NN.Y.Y.....',
    'NN..........',
    '............',
    '............',
  ],
  shield: [
    '..SSSSSSSS..',
    '.SWWWWWWWWS.',
    '.SWBBBBBBWS.',
    '.SWBWWWWBWS.',
    '.SWBWWWWBWS.',
    '.SWBBBBBBWS.',
    '..SWBBBBWS..',
    '..SWBBBBWS..',
    '...SWBBWS...',
    '....SWWS....',
    '.....SS.....',
    '............',
  ],
  wand: [
    '........BB..',
    '.......BWWB.',
    '.......BWWB.',
    '......NNBB..',
    '.....NN.....',
    '....NN......',
    '...NN.......',
    '..NN........',
    '.NN.........',
    'NN..........',
    '............',
    '............',
  ],
  spellblade: [
    '.........BB.',
    '........BWW.',
    '.......BWWB.',
    '......BWWB..',
    '.....BWWB...',
    '..PPBWWB....',
    '...PPPB.....',
    '..VPPP......',
    '.VV.P.P.....',
    'VV..........',
    '............',
    '............',
  ],
  clock: [
    '...YYYYYY...',
    '..YWWWWWWY..',
    '.YWKKKKKKWY.',
    '.YWKKWKKKWY.',
    'YWKKKWKKKKWY',
    'YWKKKWWWKKWY',
    'YWKKKKKKKKWY',
    'YWKKKKKKKKWY',
    '.YWKKKKKKWY.',
    '.YWKKKKKKWY.',
    '..YWWWWWWY..',
    '...YYYYYY...',
  ],
  star: [
    '.....YY.....',
    '.....YY.....',
    '....YYYY....',
    'YYYYWWWWYYYY',
    '.YYYWWWWYYY.',
    '..YYYYYYYY..',
    '..YYYYYYYY..',
    '.YYYY..YYYY.',
    'YYYY....YYYY',
    'YY........YY',
    '............',
    '............',
  ],
  scroll: [
    '..YYYYYYYY..',
    '.YWWWWWWWWY.',
    '.YWPPPPPPWY.',
    '..YWWWWWWY..',
    '..YWPPPPWY..',
    '..YWWWWWWY..',
    '..YWPPPPWY..',
    '..YWWWWWWY..',
    '.YWWWWWWWWY.',
    '.YYYYYYYYYY.',
    '............',
    '............',
  ],
  anvil: [
    '............',
    '............',
    '..SSSSSSSS..',
    '.SSSSSSSSSS.',
    'DDDDDDDDDDDD',
    '...DDDDDD...',
    '....DDDD....',
    '....DDDD....',
    '..DDDDDDDD..',
    '.DDDDDDDDDD.',
    '............',
    '............',
  ],
  bag: [
    '....NNNN....',
    '...NYYYYN...',
    '....NNNN....',
    '..NNNNNNNN..',
    '.NNNNNNNNNN.',
    'NNNNYYYYNNNN',
    'NNNNYYYYNNNN',
    'NNNNNNNNNNNN',
    'NNNNNNNNNNNN',
    '.NNNNNNNNNN.',
    '..NNNNNNNN..',
    '............',
  ],
  play: [
    '...WW.......',
    '...WWWW.....',
    '...WWWWWW...',
    '...WWWWWWWW.',
    '...WWWWWWWWW',
    '...WWWWWWWWW',
    '...WWWWWWWW.',
    '...WWWWWW...',
    '...WWWW.....',
    '...WW.......',
    '............',
    '............',
  ],
  crown: [
    '............',
    '.Y...YY...Y.',
    '.YY.YYYY.YY.',
    '.YYYYYYYYYY.',
    '.YYBYYYYBYY.',
    '.YYYYYYYYYY.',
    '.OOOOOOOOOO.',
    '.YYYYYYYYYY.',
    '............',
    '............',
    '............',
    '............',
  ],
  ring: [
    '.....BB.....',
    '....BWWB....',
    '....YYYY....',
    '..YY....YY..',
    '.YY......YY.',
    '.YY......YY.',
    '.YY......YY.',
    '..YY....YY..',
    '...YYYYYY...',
    '............',
    '............',
    '............',
  ],
  ice: [
    '.....WW.....',
    '..B..WW..B..',
    '...B.BB.B...',
    '.WW.BBBB.WW.',
    'WWWWBWWBWWWW',
    '.WW.BBBB.WW.',
    '...B.BB.B...',
    '..B..WW..B..',
    '.....WW.....',
    '............',
    '............',
    '............',
  ],
  flame: [
    '.....RR.....',
    '....RRRR....',
    '...RROORR...',
    '..RROOOORR..',
    '.RROOYYOORR.',
    '.RROYYYYORR.',
    '.RROYYYYORR.',
    '..RROYYORR..',
    '...RRRRRR...',
    '....RRRR....',
    '............',
    '............',
  ],
  lightning: [
    '......YYYY..',
    '.....YYYY...',
    '....YYYY....',
    '...YYYY.....',
    '..YYYYYYYY..',
    '.....YYYY...',
    '....YYYY....',
    '...YYYY.....',
    '..YYYY......',
    '.YY.........',
    '............',
    '............',
  ],
  heal_spark: [
    '.....GG.....',
    '.....GG.....',
    '....GGGG....',
    '.GGGGWWGGGG.',
    'GGGGWWWWGGGG',
    '.GGGGWWGGGG.',
    '....GGGG....',
    '.....GG.....',
    '.....GG.....',
    '............',
    '............',
    '............',
  ],
  boots: [
    '....NNNN....',
    '....NNNN....',
    '....NNNN....',
    '....NNNN....',
    '....NNNNNN..',
    '...NNNNNNNN.',
    '..NNNNNNNNNN',
    '..YYYYYYYYYY',
    '............',
    '............',
    '............',
    '............',
  ],
};

function PixelIcon({
  name,
  size = 16,
  className = '',
}: {
  name: PixelIconName;
  size?: number;
  className?: string;
}) {
  const matrix = PIXEL_ICONS[name] || PIXEL_ICONS.star;
  return (
    <svg
      width={size}
      height={size}
      viewBox="0 0 12 12"
      shapeRendering="crispEdges"
      className={`inline-block shrink-0 ${className}`}
    >
      {matrix.map((row, y) =>
        row.split('').map((ch, x) => {
          if (ch === '.') return null;
          return (
            <rect
              key={`${x}-${y}`}
              x={x}
              y={y}
              width={1}
              height={1}
              fill={ICON_PALETTE[ch] || '#ffffff'}
            />
          );
        })
      )}
    </svg>
  );
}

// ==========================================
// 3. マスターデータ (Classes, Stages, Skills, Achievements)
// ==========================================
const CLASS_INFO: Record<
  ClassType,
  {
    name: string;
    subtitle: string;
    desc: string;
    hpMult: number;
    atkMult: number;
    magMult: number;
    color: string;
    icon: PixelIconName;
  }
> = {
  swordsman: {
    name: '剣士',
    subtitle: '白銀の聖剣使い',
    desc: '高いHPと物理攻撃力を誇る前衛型。鋭い斬撃波と会心の一撃で敵を粉砕する。',
    hpMult: 1.35,
    atkMult: 1.35,
    magMult: 0.7,
    color: '#f87171',
    icon: 'sword',
  },
  mage: {
    name: '魔法使い',
    subtitle: '氷結の精霊術師',
    desc: '圧倒的な魔力と氷結魔法を操る。敵を凍てつかせて攻撃速度を大幅に下げる。',
    hpMult: 0.85,
    atkMult: 0.65,
    magMult: 1.45,
    color: '#38bdf8',
    icon: 'wand',
  },
  spellblade: {
    name: '魔法剣士',
    subtitle: '蒼氷の魔導剣士',
    desc: '物理と魔法の双方を扱う万能型。手数とスキル回転率に優れたバランス型。',
    hpMult: 1.1,
    atkMult: 1.05,
    magMult: 1.05,
    color: '#c084fc',
    icon: 'spellblade',
  },
};

const STAGE_INFO: Record<
  StageId,
  {
    name: string;
    difficulty: number;
    desc: string;
    rewardMult: number;
    skyTop: string;
    skyMid: string;
    groundTop: string;
    groundBase: string;
  }
> = {
  forest: {
    name: '1. 迷いの森',
    difficulty: 1.0,
    desc: '精霊が棲む静かな森。初心者向けの狩場。',
    rewardMult: 1.0,
    skyTop: '#0f172a',
    skyMid: '#1e1b4b',
    groundTop: '#15803d',
    groundBase: '#334155',
  },
  valley: {
    name: '2. 氷結の渓谷',
    difficulty: 1.85,
    desc: '吹雪舞う極寒の地。レア装備のドロップ率が上昇。',
    rewardMult: 1.75,
    skyTop: '#082f49',
    skyMid: '#0c4a6e',
    groundTop: '#7dd3fc',
    groundBase: '#1e293b',
  },
  castle: {
    name: '3. 魔王城跡',
    difficulty: 3.2,
    desc: '強敵がひしめく最深部。伝説級装備を狙う上級者向け。',
    rewardMult: 3.0,
    skyTop: '#2e1065',
    skyMid: '#4c0519',
    groundTop: '#991b1b',
    groundBase: '#18181b',
  },
};

const ALL_SKILLS: SkillDef[] = [
  {
    id: 'spin_slash',
    name: '烈風回転斬り',
    type: 'phys',
    synergy: 'swordsman',
    cd: 3.4,
    power: 1.85,
    desc: '剣を高速回転させ前方に強力な斬撃波を放つ（物理185%）',
    unlockCost: 0,
    color: '#f87171',
    icon: 'sword',
  },
  {
    id: 'frost_nova',
    name: 'フロストノヴァ',
    type: 'mag',
    synergy: 'mage',
    cd: 3.8,
    power: 1.9,
    desc: '極寒の冷気を放ち魔法ダメージ＋敵を3秒間凍結減速（魔力190%）',
    unlockCost: 0,
    color: '#38bdf8',
    icon: 'ice',
  },
  {
    id: 'ice_enchant',
    name: '氷刃連撃',
    type: 'hybrid',
    synergy: 'spellblade',
    cd: 3.1,
    power: 1.7,
    desc: '冷気を纏った剣技と魔力波を同時に放つ（攻撃+魔力の170%）',
    unlockCost: 0,
    color: '#c084fc',
    icon: 'spellblade',
  },
  {
    id: 'spirit_shield',
    name: '精霊の癒し',
    type: 'buff',
    cd: 7.2,
    power: 0.24,
    desc: '精霊の加護により最大HPの24%を即座に回復する',
    unlockCost: 15,
    color: '#4ade80',
    icon: 'heal_spark',
  },
  {
    id: 'icicle_lance',
    name: 'アイシクルランス',
    type: 'mag',
    synergy: 'mage',
    cd: 4.6,
    power: 2.65,
    desc: '巨大な氷槍を射出し敵を貫く特大魔法ダメージ（魔力265%）',
    unlockCost: 30,
    color: '#7dd3fc',
    icon: 'crystal',
  },
  {
    id: 'gale_thrust',
    name: '疾風迅雷突き',
    type: 'phys',
    synergy: 'swordsman',
    cd: 4.1,
    power: 2.45,
    desc: '神速の踏み込みから急所を貫く高威力物理技（物理245%）',
    unlockCost: 30,
    color: '#fbbf24',
    icon: 'lightning',
  },
  {
    id: 'crimson_flare',
    name: '紅蓮魔導閃',
    type: 'hybrid',
    synergy: 'spellblade',
    cd: 5.5,
    power: 3.0,
    desc: '紅蓮の魔力を刃に宿して放つ奥義（攻撃+魔力の300%）',
    unlockCost: 45,
    color: '#f97316',
    icon: 'flame',
  },
  {
    id: 'absolute_zero',
    name: 'アブソリュート・ゼロ',
    type: 'hybrid',
    cd: 8.2,
    power: 3.9,
    desc: 'すべてを凍てつかせる究極奥義（攻撃+魔力の390%超絶ダメージ）',
    unlockCost: 70,
    color: '#e879f9',
    icon: 'crown',
  },
];

const ACHIEVEMENTS: Achievement[] = [
  { id: 'kill_15', title: '駆け出しの冒険者', desc: 'モンスターを累計15体討伐', target: 15, statKey: 'totalKills', rewardCrystal: 10, rewardGold: 100 },
  { id: 'kill_100', title: '百戦錬磨の銀髪', desc: 'モンスターを累計100体討伐', target: 100, statKey: 'totalKills', rewardCrystal: 25, rewardGold: 400 },
  { id: 'wave_20', title: '深淵への到達者', desc: '1回の冒険で討伐数20に到達', target: 20, statKey: 'maxWave', rewardCrystal: 20, rewardGold: 300 },
  { id: 'leg_1', title: '伝説の目撃者', desc: 'Legendary装備を1個獲得', target: 1, statKey: 'legendariesFound', rewardCrystal: 30, rewardGold: 500 },
  { id: 'gold_2000', title: '王国の富豪', desc: '累計2000Gを獲得', target: 2000, statKey: 'totalGold', rewardCrystal: 20, rewardGold: 600 },
];

const RARITY_COLORS: Record<Rarity, string> = {
  Common: '#cbd5e1',
  Magic: '#60a5fa',
  Rare: '#facc15',
  Epic: '#c084fc',
  Legendary: '#fb923c',
};

const RARITY_BG: Record<Rarity, string> = {
  Common: 'border-slate-400 bg-slate-900/90',
  Magic: 'border-blue-400 bg-blue-950/60',
  Rare: 'border-yellow-400 bg-yellow-950/50',
  Epic: 'border-purple-400 bg-purple-950/60',
  Legendary: 'border-orange-400 bg-orange-950/70',
};

// ==========================================
// 4. 20x20 / 16x16 ピクセルアートスプライトデータ
// ==========================================
const SPRITE_PALETTE: Record<string, string> = {
  '.': 'transparent',
  H: '#f8fafc', // 銀髪ハイライト
  S: '#cbd5e1', // 銀髪シャドウ
  F: '#ffe4d6', // 肌
  E: '#9333ea', // 紫の瞳
  W: '#ffffff', // 白衣装
  P: '#7e22ce', // 紫アクセント
  L: '#d8b4fe', // 薄紫装飾
  G: '#fbbf24', // 金装飾
  B: '#38bdf8', // 氷/魔導宝玉
  K: '#0f172a', // 輪郭
  R: '#ef4444', // 赤
  M: '#22c55e', // 緑
  D: '#15803d', // 濃緑
  O: '#9a3412', // 茶
  N: '#94a3b8', // 骨/鋼鉄
};

// 20x20 銀髪・紫瞳・エルフ耳・白紫衣装のヒロイン
const HERO_20_SPRITE = [
  '......HHHHHHHH......',
  '....HHHHHHHHHHHH....',
  '...HHSSSSSSSSSSHH...',
  '..HHFFFFFFFFFFFFHH..',
  '.FFFHFFFEFFFFEFFFHFF',
  '..HHFFFFFFFFFFFFHH..',
  '..HHFFFFWWWWFFFFHH..',
  '...HHWWPWWWWPWWWH...',
  '..HHHWWWWWWWWWWWHH..',
  '..HH.PWWWWWWWWP.HH..',
  '.HH..WWWWWWWWWW..HH.',
  '.....PPWWWWWWPP.....',
  '....PPWWWWWWWWPP....',
  '.....WWWW..WWWW.....',
  '.....PPPP..PPPP.....',
  '......WW....WW......',
  '......PP....PP......',
  '....................',
  '....................',
  '....................',
];

const SLIME_SPRITE = [
  '................',
  '................',
  '................',
  '......MMMM......',
  '....MMMMMMMM....',
  '...MMMMMMMMMM...',
  '..MMMRMMMMRMMM..',
  '..MMMMMMMMMMMM..',
  '.MMMMMMMMMMMMMM.',
  '.DDDDDDDDDDDDDD.',
  '................',
  '................',
  '................',
  '................',
  '................',
  '................',
];

const GOBLIN_SPRITE = [
  '.....DDDDDD.....',
  '....DDDDDDDD....',
  '...DDFDDDDDFD...',
  '....DDDDDDDD....',
  '.....OOOOOO.....',
  '....OOOOOOOO....',
  '...DOOOOOOOOD...',
  '....OOOOOOOO....',
  '.....DD..DD.....',
  '.....OO..OO.....',
  '................',
  '................',
  '................',
  '................',
  '................',
  '................',
];

const SKELETON_SPRITE = [
  '.....NNNNNN.....',
  '....NNNNNNNN....',
  '....NNKNNKNN....',
  '.....NNNNNN.....',
  '......NNNN......',
  '....NNNNNNNN....',
  '...NN.NNNN.NN...',
  '...NN.NNNN.NN...',
  '......NNNN......',
  '.....NN..NN.....',
  '.....NN..NN.....',
  '................',
  '................',
  '................',
  '................',
  '................',
];

const WOLF_SPRITE = [
  '................',
  '..NN........NN..',
  '..NNNN....NNNN..',
  '.NNNNNNNNNNNNNN.',
  '.NNRRNNNNNNRRNN.',
  '.NNNNNNNNNNNNNN.',
  '..NNNNNNNNNNNN..',
  '...NNNNNNNNNN...',
  '...NN..NN..NN...',
  '..NN...NN...NN..',
  '................',
  '................',
  '................',
  '................',
  '................',
  '................',
];

const BOSS_SPRITE = [
  '..GG........GG..',
  '.GGGG......GGGG.',
  '.PPPPPPPPPPPPPP.',
  'PPPPPPPPPPPPPPPP',
  'PPPRRRPPPPRRRPPP',
  'PPPPPPPPPPPPPPPP',
  'PPGGGGPPPPGGGGPP',
  'PPPPPPPPPPPPPPPP',
  '.PPPPPPPPPPPPPP.',
  '..PPPP....PPPP..',
  '..GGGG....GGGG..',
  '................',
  '................',
  '................',
  '................',
  '................',
];

function drawPixelMatrix(
  ctx: CanvasRenderingContext2D,
  matrix: string[],
  x: number,
  y: number,
  scale: number,
  flipX = false,
  flashWhite = false
) {
  const width = matrix[0]?.length || 16;
  ctx.save();
  if (flipX) {
    ctx.translate(x + width * scale, y);
    ctx.scale(-1, 1);
    x = 0;
    y = 0;
  }
  for (let row = 0; row < matrix.length; row++) {
    const line = matrix[row];
    for (let col = 0; col < line.length; col++) {
      const ch = line[col];
      if (ch === '.') continue;
      ctx.fillStyle = flashWhite ? '#ffffff' : SPRITE_PALETTE[ch] || '#fff';
      ctx.fillRect(Math.floor(x + col * scale), Math.floor(y + row * scale), scale, scale);
    }
  }
  ctx.restore();
}

// ==========================================
// 5. ディアブロ風ランダム装備生成ロジック
// ==========================================
const SLOT_LABELS: Record<SlotType, string> = {
  weapon: '武器',
  armor: '防具',
  head: '頭飾',
  accessory: '精霊石',
};

const WEAPON_TEMPLATES: { name: string; icon: PixelIconName; stat: 'atk' | 'mag' }[] = [
  { name: '白銀の細剣', icon: 'sword', stat: 'atk' },
  { name: '王国の聖剣', icon: 'sword', stat: 'atk' },
  { name: '氷晶のワンド', icon: 'wand', stat: 'mag' },
  { name: '星屑のスタッフ', icon: 'wand', stat: 'mag' },
  { name: '蒼氷の魔導剣', icon: 'spellblade', stat: 'atk' },
  { name: '精霊のルーン剣', icon: 'spellblade', stat: 'mag' },
];

const ARMOR_NAMES = ['白紫の精霊衣', '銀糸のローブ', '白銀の胸当て', '氷結のドレス', '守護騎士の軽鎧'];
const HEAD_NAMES = ['銀細工のサークレット', '精霊の髪飾り', '氷冠のティアラ', '白翼のヘアピン'];
const ACC_NAMES = ['大精霊の輝石', '氷結の指輪', '時の砂時計', '魔力の護符', '蒼き涙のペンダント'];

const AFFIX_POOL: { stat: Affix['stat']; label: string; min: number; max: number; isPercent?: boolean }[] = [
  { stat: 'atk', label: '物理攻撃力', min: 3, max: 9 },
  { stat: 'mag', label: '魔法攻撃力', min: 3, max: 9 },
  { stat: 'hp', label: '最大HP', min: 18, max: 55 },
  { stat: 'crit', label: '会心率', min: 3, max: 8, isPercent: true },
  { stat: 'cdr', label: 'スキル短縮', min: 3, max: 8, isPercent: true },
  { stat: 'lifesteal', label: '攻撃時HP吸収', min: 1, max: 4 },
  { stat: 'goldBonus', label: '獲得ゴールド', min: 5, max: 15, isPercent: true },
];

const LEGENDARY_EFFECTS = [
  '【固有】スキル発動時、追加で追尾氷弾を放つ',
  '【固有】会心ダメージ倍率が大幅に上昇する',
  '【固有】敵撃破時に全スキルCTを1秒短縮',
  '【固有】HP50%以下で被ダメージ25%軽減',
];

function generateRandomEquipment(itemLevel: number, forceRarity?: Rarity): Equipment {
  const slots: SlotType[] = ['weapon', 'armor', 'head', 'accessory'];
  const slot = slots[Math.floor(Math.random() * slots.length)];

  const roll = Math.random() * 100;
  let rarity: Rarity = 'Common';
  if (forceRarity) rarity = forceRarity;
  else if (roll < 4.5) rarity = 'Legendary';
  else if (roll < 16) rarity = 'Epic';
  else if (roll < 40) rarity = 'Rare';
  else if (roll < 72) rarity = 'Magic';

  const rarityMult: Record<Rarity, number> = {
    Common: 1.0,
    Magic: 1.25,
    Rare: 1.55,
    Epic: 1.95,
    Legendary: 2.5,
  };

  const affixCountMap: Record<Rarity, number> = {
    Common: 1,
    Magic: 2,
    Rare: 3,
    Epic: 4,
    Legendary: 4,
  };

  const scale = 1 + (itemLevel - 1) * 0.24;
  const mult = rarityMult[rarity] * scale;

  let baseName = '';
  let icon: PixelIconName = 'sword';
  let baseStat: Equipment['baseStat'] = { stat: 'atk', value: 5 };

  if (slot === 'weapon') {
    const tpl = WEAPON_TEMPLATES[Math.floor(Math.random() * WEAPON_TEMPLATES.length)];
    baseName = tpl.name;
    icon = tpl.icon;
    baseStat = {
      stat: tpl.stat,
      value: Math.round((8 + Math.random() * 4) * mult),
    };
  } else if (slot === 'armor') {
    baseName = ARMOR_NAMES[Math.floor(Math.random() * ARMOR_NAMES.length)];
    icon = 'shield';
    baseStat = { stat: 'hp', value: Math.round((36 + Math.random() * 15) * mult) };
  } else if (slot === 'head') {
    baseName = HEAD_NAMES[Math.floor(Math.random() * HEAD_NAMES.length)];
    icon = 'crown';
    baseStat = { stat: 'mag', value: Math.round((6 + Math.random() * 3) * mult) };
  } else {
    baseName = ACC_NAMES[Math.floor(Math.random() * ACC_NAMES.length)];
    icon = Math.random() > 0.5 ? 'ring' : 'crystal';
    baseStat = { stat: 'atk', value: Math.round((6 + Math.random() * 3) * mult) };
  }

  const count = affixCountMap[rarity];
  const shuffled = [...AFFIX_POOL].sort(() => Math.random() - 0.5);
  const affixes: Affix[] = shuffled.slice(0, count).map((a) => ({
    stat: a.stat,
    label: a.label,
    value: Math.max(1, Math.round((a.min + Math.random() * (a.max - a.min)) * (a.isPercent ? 1 : scale))),
    isPercent: a.isPercent,
  }));

  const prefixes: Record<Rarity, string> = {
    Common: '',
    Magic: '上質な',
    Rare: '精霊の',
    Epic: '王家の',
    Legendary: '伝説の',
  };

  return {
    id: Math.random().toString(36).substring(2, 9),
    name: `${prefixes[rarity]}${baseName}`,
    slot,
    icon,
    rarity,
    level: itemLevel,
    plus: 0,
    baseStat,
    affixes,
    legendaryEffect:
      rarity === 'Legendary'
        ? LEGENDARY_EFFECTS[Math.floor(Math.random() * LEGENDARY_EFFECTS.length)]
        : undefined,
  };
}

// ==========================================
// 6. 初期セーブデータ & ステータス計算ヘルパー
// ==========================================
const INITIAL_SAVE: SaveData = {
  gold: 150,
  crystals: 20,
  stones: 15,
  selectedClass: 'spellblade',
  selectedStage: 'forest',
  upgrades: { hp: 0, atk: 0, mag: 0, potion: 0, dropRate: 0 },
  unlockedSkills: ['spin_slash', 'frost_nova', 'ice_enchant'],
  equippedSkills: ['ice_enchant', 'frost_nova'],
  equipped: {
    weapon: {
      id: 'init_w',
      name: '見習いの氷晶剣',
      slot: 'weapon',
      icon: 'spellblade',
      rarity: 'Common',
      level: 1,
      plus: 0,
      baseStat: { stat: 'atk', value: 9 },
      affixes: [{ stat: 'mag', label: '魔法攻撃力', value: 6 }],
    },
    armor: {
      id: 'init_a',
      name: '旅立ちの白紫ローブ',
      slot: 'armor',
      icon: 'shield',
      rarity: 'Common',
      level: 1,
      plus: 0,
      baseStat: { stat: 'hp', value: 32 },
      affixes: [{ stat: 'cdr', label: 'スキル短縮', value: 3, isPercent: true }],
    },
    head: null,
    accessory: null,
  },
  inventory: [],
  claimedAchievements: [],
  stats: {
    totalKills: 0,
    maxWave: 0,
    legendariesFound: 0,
    totalGold: 0,
  },
};

function computeTotalStats(save: SaveData) {
  const cls = CLASS_INFO[save.selectedClass];
  let baseHp = 145 + save.upgrades.hp * 25;
  let baseAtk = 15 + save.upgrades.atk * 3;
  let baseMag = 15 + save.upgrades.mag * 3;
  let crit = 8;
  let cdr = 0;
  let lifesteal = 0;
  let goldBonus = 0;

  (Object.keys(save.equipped) as SlotType[]).forEach((slot) => {
    const item = save.equipped[slot];
    if (!item) return;
    const plusMult = 1 + item.plus * 0.15;
    const bVal = Math.round(item.baseStat.value * plusMult);
    if (item.baseStat.stat === 'hp') baseHp += bVal;
    if (item.baseStat.stat === 'atk') baseAtk += bVal;
    if (item.baseStat.stat === 'mag') baseMag += bVal;

    item.affixes.forEach((af) => {
      if (af.stat === 'hp') baseHp += af.value;
      if (af.stat === 'atk') baseAtk += af.value;
      if (af.stat === 'mag') baseMag += af.value;
      if (af.stat === 'crit') crit += af.value;
      if (af.stat === 'cdr') cdr += af.value;
      if (af.stat === 'lifesteal') lifesteal += af.value;
      if (af.stat === 'goldBonus') goldBonus += af.value;
    });
  });

  return {
    maxHp: Math.round(baseHp * cls.hpMult),
    atk: Math.round(baseAtk * cls.atkMult),
    mag: Math.round(baseMag * cls.magMult),
    crit: Math.min(80, crit),
    cdr: Math.min(55, cdr),
    lifesteal,
    goldBonus,
    maxPotions: 2 + save.upgrades.potion,
    dropRate: 28 + save.upgrades.dropRate * 3,
  };
}

// ==========================================
// 7. メインコンポーネント (App)
// ==========================================
export default function App() {
  const [save, setSave] = useState<SaveData>(() => {
    try {
      const raw = localStorage.getItem('pixel_hack_slash_save_v2');
      if (raw) return { ...INITIAL_SAVE, ...JSON.parse(raw) };
    } catch {}
    return INITIAL_SAVE;
  });

  useEffect(() => {
    try {
      localStorage.setItem('pixel_hack_slash_save_v2', JSON.stringify(save));
    } catch {}
  }, [save]);

  const [mode, setMode] = useState<'town' | 'battle' | 'result'>('town');
  const [townTab, setTownTab] = useState<'equip' | 'upgrade' | 'skills' | 'achievements'>('equip');
  const [selectedInvItem, setSelectedInvItem] = useState<Equipment | null>(null);
  const [toastMsg, setToastMsg] = useState<string | null>(null);

  const showToast = (msg: string) => {
    setToastMsg(msg);
    setTimeout(() => setToastMsg((prev) => (prev === msg ? null : prev)), 2500);
  };

  const [lastResult, setLastResult] = useState<{
    kills: number;
    gold: number;
    crystals: number;
    loots: Equipment[];
    levelReached: number;
  } | null>(null);

  // ==========================================
  // 戦闘ステート & Canvas Ref
  // ==========================================
  const canvasRef = useRef<HTMLCanvasElement | null>(null);
  const [gameSpeed, setGameSpeed] = useState<1 | 2 | 3>(1);
  const [hudState, setHudState] = useState({
    hp: 100,
    maxHp: 100,
    xp: 0,
    maxXp: 30,
    level: 1,
    kills: 0,
    gold: 0,
    crystals: 0,
    potions: 2,
    maxPotions: 2,
    skillCds: {} as Record<string, number>,
    logs: [] as string[],
  });
  const [levelUpChoices, setLevelUpChoices] = useState<RoguelikeChoice[] | null>(null);

  const battleRef = useRef<any>(null);

  const startAdventure = () => {
    const computed = computeTotalStats(save);
    const skillCds: Record<string, number> = {};
    save.equippedSkills.forEach((id) => {
      skillCds[id] = 0;
    });

    battleRef.current = {
      running: true,
      paused: false,
      scrollX: 0,
      walkCycle: 0,
      attackAnim: 0,
      heroX: 82,
      heroY: 162,
      hp: computed.maxHp,
      maxHp: computed.maxHp,
      atk: computed.atk,
      mag: computed.mag,
      crit: computed.crit,
      cdr: computed.cdr,
      lifesteal: computed.lifesteal,
      goldBonus: computed.goldBonus,
      dropRate: computed.dropRate,
      skillPowerMult: 1.0,
      xp: 0,
      maxXp: 25,
      level: 1,
      kills: 0,
      goldEarned: 0,
      crystalsEarned: 0,
      loots: [] as Equipment[],
      potions: computed.maxPotions,
      maxPotions: computed.maxPotions,
      basicAttackTimer: 0,
      skillCds,
      enemy: null as Enemy | null,
      spawnTimer: 0.55,
      projectiles: [] as Projectile[],
      particles: [] as Particle[],
      floatingTexts: [] as FloatingText[],
      logs: [`【${STAGE_INFO[save.selectedStage].name}】へ出発した！`],
      screenShake: 0,
    };

    setLevelUpChoices(null);
    setHudState({
      hp: computed.maxHp,
      maxHp: computed.maxHp,
      xp: 0,
      maxXp: 25,
      level: 1,
      kills: 0,
      gold: 0,
      crystals: 0,
      potions: computed.maxPotions,
      maxPotions: computed.maxPotions,
      skillCds,
      logs: [`【${STAGE_INFO[save.selectedStage].name}】へ出発した！`],
    });
    setMode('battle');
  };

  const usePotion = () => {
    const b = battleRef.current;
    if (!b || !b.running || b.paused) return;
    if (b.potions <= 0 || b.hp >= b.maxHp) return;

    b.potions -= 1;
    const heal = Math.round(b.maxHp * 0.45);
    b.hp = Math.min(b.maxHp, b.hp + heal);
    b.floatingTexts.push({
      id: Math.random(),
      x: b.heroX + 22,
      y: b.heroY - 12,
      text: `+${heal}`,
      color: '#4ade80',
      vy: -35,
      life: 1.0,
    });
    for (let i = 0; i < 14; i++) {
      b.particles.push({
        x: b.heroX + 28,
        y: b.heroY + 20,
        vx: (Math.random() - 0.5) * 65,
        vy: -Math.random() * 65 - 10,
        size: 4,
        color: '#4ade80',
        life: 0.7,
        maxLife: 0.7,
      });
    }
    b.logs = [`ポーション使用！HPが${heal}回復！`, ...b.logs.slice(0, 4)];
  };

  const triggerLevelUp = useCallback((b: any) => {
    b.paused = true;
    const pool: RoguelikeChoice[] = [
      {
        id: 'atk_up',
        title: '剛力の祝福',
        desc: '冒険中の物理攻撃力 +22%',
        icon: 'sword',
        apply: (st) => {
          st.atk = Math.round(st.atk * 1.22);
        },
      },
      {
        id: 'mag_up',
        title: '精霊の共鳴',
        desc: '冒険中の魔法攻撃力 +22%',
        icon: 'wand',
        apply: (st) => {
          st.mag = Math.round(st.mag * 1.22);
        },
      },
      {
        id: 'hp_up',
        title: '生命の泉',
        desc: '最大HP +25% ＆ HPを35%回復',
        icon: 'heart',
        apply: (st) => {
          st.maxHp = Math.round(st.maxHp * 1.25);
          st.hp = Math.min(st.maxHp, st.hp + Math.round(st.maxHp * 0.35));
        },
      },
      {
        id: 'cdr_up',
        title: '迅速の詠唱',
        desc: 'スキルクールタイム短縮 +12%',
        icon: 'clock',
        apply: (st) => {
          st.cdr = Math.min(70, st.cdr + 12);
        },
      },
      {
        id: 'crit_up',
        title: '氷の眼差し',
        desc: '会心率 +12%',
        icon: 'star',
        apply: (st) => {
          st.crit = Math.min(95, st.crit + 12);
        },
      },
      {
        id: 'skill_up',
        title: '奥義増幅',
        desc: '全スキル威力 +25%',
        icon: 'scroll',
        apply: (st) => {
          st.skillPowerMult += 0.25;
        },
      },
      {
        id: 'potion_refill',
        title: '緊急補給',
        desc: 'HP50%回復 ＆ ポーション+1補充',
        icon: 'potion',
        apply: (st) => {
          st.potions = Math.min(st.maxPotions, st.potions + 1);
          st.hp = Math.min(st.maxHp, st.hp + Math.round(st.maxHp * 0.5));
        },
      },
    ];
    const picked = [...pool].sort(() => Math.random() - 0.5).slice(0, 3);
    setLevelUpChoices(picked);
  }, []);

  const handleSelectChoice = (choice: RoguelikeChoice) => {
    const b = battleRef.current;
    if (!b) return;
    choice.apply(b);
    b.logs = [`Lv.${b.level} 「${choice.title}」を獲得！`, ...b.logs.slice(0, 4)];
    b.paused = false;
    setLevelUpChoices(null);
  };

  const finishAdventure = useCallback((b: any) => {
    b.running = false;
    const legCount = b.loots.filter((i: Equipment) => i.rarity === 'Legendary').length;
    const finalGold = Math.round(b.goldEarned * (1 + b.goldBonus / 100));

    setSave((prev) => ({
      ...prev,
      gold: prev.gold + finalGold,
      crystals: prev.crystals + b.crystalsEarned,
      inventory: [...b.loots, ...prev.inventory].slice(0, 45),
      stats: {
        totalKills: prev.stats.totalKills + b.kills,
        maxWave: Math.max(prev.stats.maxWave, b.kills),
        legendariesFound: prev.stats.legendariesFound + legCount,
        totalGold: prev.stats.totalGold + finalGold,
      },
    }));

    setLastResult({
      kills: b.kills,
      gold: finalGold,
      crystals: b.crystalsEarned,
      loots: b.loots,
      levelReached: b.level,
    });
    setMode('result');
  }, []);

  // ==========================================
  // 8. バトルループ & 20x20ピクセルCanvas描画
  // ==========================================
  useEffect(() => {
    if (mode !== 'battle') return;

    let animId: number;
    let lastTime = performance.now();
    let hudSyncTimer = 0;

    const stage = STAGE_INFO[save.selectedStage];

    const spawnEnemy = (kills: number): Enemy => {
      const wave = kills + 1;
      const isBoss = wave % 10 === 0;
      const scale = Math.pow(1.13, wave - 1) * stage.difficulty;

      if (isBoss) {
        return {
          name: `深淵の魔王騎士 Lv.${wave}`,
          type: 'boss',
          x: 490,
          y: 142,
          hp: Math.round(230 * scale),
          maxHp: Math.round(230 * scale),
          atk: Math.round(18 * scale),
          attackTimer: 0,
          attackInterval: 1.55,
          xp: Math.round(35 * scale),
          gold: Math.round(45 * scale * stage.rewardMult),
          isBoss: true,
          hitFlash: 0,
          slowTimer: 0,
        };
      }

      const types: { type: Enemy['type']; name: string; hpM: number; atkM: number }[] = [
        { type: 'slime', name: 'フォレストスライム', hpM: 0.85, atkM: 0.85 },
        { type: 'goblin', name: 'ゴブリン斥候', hpM: 1.0, atkM: 1.0 },
        { type: 'wolf', name: '氷牙の魔狼', hpM: 1.1, atkM: 1.15 },
        { type: 'skeleton', name: 'スケルトン兵', hpM: 1.25, atkM: 1.1 },
      ];
      const pick = types[Math.floor(Math.random() * types.length)];
      return {
        name: `${pick.name} Lv.${wave}`,
        type: pick.type,
        x: 490,
        y: 162,
        hp: Math.round(54 * scale * pick.hpM),
        maxHp: Math.round(54 * scale * pick.hpM),
        atk: Math.round(8 * scale * pick.atkM),
        attackTimer: 0,
        attackInterval: 1.4,
        xp: Math.round(12 * Math.pow(1.08, wave - 1)),
        gold: Math.round(10 * Math.pow(1.09, wave - 1) * stage.rewardMult),
        isBoss: false,
        hitFlash: 0,
        slowTimer: 0,
      };
    };

    const dealDamageToEnemy = (b: any, rawDmg: number, isCrit: boolean, color = '#ffffff') => {
      if (!b.enemy) return;
      const finalDmg = Math.max(1, Math.round(rawDmg * (isCrit ? 1.75 : 1)));
      b.enemy.hp -= finalDmg;
      b.enemy.hitFlash = 0.12;

      if (b.lifesteal > 0) {
        b.hp = Math.min(b.maxHp, b.hp + b.lifesteal);
      }

      b.floatingTexts.push({
        id: Math.random(),
        x: b.enemy.x + 20 + (Math.random() - 0.5) * 20,
        y: b.enemy.y - 6,
        text: isCrit ? `${finalDmg}!` : `${finalDmg}`,
        color: isCrit ? '#facc15' : color,
        vy: -45,
        life: 0.85,
        isCrit,
      });

      for (let i = 0; i < (isCrit ? 10 : 5); i++) {
        b.particles.push({
          x: b.enemy.x + 24,
          y: b.enemy.y + 24,
          vx: (Math.random() - 0.5) * 90,
          vy: (Math.random() - 0.5) * 90,
          size: isCrit ? 4 : 3,
          color: isCrit ? '#facc15' : color,
          life: 0.4,
          maxLife: 0.4,
        });
      }

      if (b.enemy.hp <= 0) {
        const defeated = b.enemy;
        b.kills += 1;
        b.goldEarned += defeated.gold;
        b.xp += defeated.xp;

        if (defeated.isBoss) {
          const crys = Math.round((5 + Math.floor(b.kills / 10) * 3) * stage.rewardMult);
          b.crystalsEarned += crys;
          b.screenShake = 0.25;
          b.logs = [`★ボス撃破！クリスタル+${crys}獲得！`, ...b.logs.slice(0, 4)];
        } else if (Math.random() < 0.22) {
          b.crystalsEarned += 1;
        }

        const effectiveDrop = b.dropRate + (save.selectedStage === 'valley' ? 8 : save.selectedStage === 'castle' ? 15 : 0);
        if (defeated.isBoss || Math.random() * 100 < effectiveDrop) {
          const itemLv = Math.max(1, Math.ceil((b.kills / 3) * stage.difficulty));
          const drop = generateRandomEquipment(
            itemLv,
            defeated.isBoss && Math.random() < 0.35 ? 'Epic' : undefined
          );
          b.loots.push(drop);
          b.logs = [`[${drop.rarity}] ${drop.name} をドロップ！`, ...b.logs.slice(0, 4)];
        }

        b.enemy = null;
        b.spawnTimer = 0.5;

        if (b.xp >= b.maxXp) {
          b.xp -= b.maxXp;
          b.level += 1;
          b.maxXp = Math.round(b.maxXp * 1.32);
          triggerLevelUp(b);
        }
      }
    };

    const loop = (now: number) => {
      const rawDt = Math.min(0.05, (now - lastTime) / 1000);
      lastTime = now;
      const b = battleRef.current;

      if (b && b.running && !b.paused) {
        const dt = rawDt * gameSpeed;
        b.walkCycle += dt * 8;
        if (b.attackAnim > 0) b.attackAnim = Math.max(0, b.attackAnim - dt * 4);
        if (b.screenShake > 0) b.screenShake = Math.max(0, b.screenShake - dt);

        if (!b.enemy) {
          b.scrollX += 88 * dt;
          b.spawnTimer -= dt;
          if (b.spawnTimer <= 0) {
            b.enemy = spawnEnemy(b.kills);
          }
        } else {
          if (b.enemy.x > 310) {
            b.scrollX += 68 * dt;
            b.enemy.x -= 135 * dt;
          } else {
            if (b.enemy.hitFlash > 0) b.enemy.hitFlash -= dt;
            if (b.enemy.slowTimer > 0) b.enemy.slowTimer -= dt;

            // 通常攻撃
            b.basicAttackTimer -= dt;
            if (b.basicAttackTimer <= 0) {
              b.basicAttackTimer = 1.02;
              b.attackAnim = 1.0;
              const isCrit = Math.random() * 100 < b.crit;
              if (save.selectedClass === 'swordsman') {
                b.projectiles.push({
                  x: b.heroX + 46,
                  y: b.heroY + 14,
                  vx: 390,
                  color: '#f87171',
                  size: 14,
                  damage: b.atk,
                  isCrit,
                  type: 'slash',
                });
              } else if (save.selectedClass === 'mage') {
                b.projectiles.push({
                  x: b.heroX + 46,
                  y: b.heroY + 16,
                  vx: 350,
                  color: '#38bdf8',
                  size: 10,
                  damage: b.mag,
                  isCrit,
                  type: 'ice',
                });
              } else {
                b.projectiles.push({
                  x: b.heroX + 46,
                  y: b.heroY + 14,
                  vx: 370,
                  color: '#c084fc',
                  size: 12,
                  damage: (b.atk + b.mag) * 0.62,
                  isCrit,
                  type: 'slash',
                });
              }
            }

            // スキル自動発動
            save.equippedSkills.forEach((skId) => {
              const sk = ALL_SKILLS.find((s) => s.id === skId);
              if (!sk) return;
              if (b.skillCds[skId] > 0) {
                b.skillCds[skId] = Math.max(0, b.skillCds[skId] - dt);
              } else if (b.enemy && b.enemy.x <= 320) {
                const cdrMult = 1 - b.cdr / 100;
                b.skillCds[skId] = sk.cd * cdrMult;
                b.attackAnim = 1.0;
                const isCrit = Math.random() * 100 < b.crit;
                const synergyMult = sk.synergy === save.selectedClass ? 1.15 : 1.0;

                if (sk.type === 'buff') {
                  const heal = Math.round(b.maxHp * sk.power);
                  b.hp = Math.min(b.maxHp, b.hp + heal);
                  b.floatingTexts.push({
                    id: Math.random(),
                    x: b.heroX + 18,
                    y: b.heroY - 12,
                    text: `+${heal}`,
                    color: '#4ade80',
                    vy: -35,
                    life: 0.9,
                  });
                } else {
                  let baseVal = b.atk;
                  if (sk.type === 'mag') baseVal = b.mag;
                  if (sk.type === 'hybrid') baseVal = (b.atk + b.mag) * 0.65;
                  const dmg = baseVal * sk.power * b.skillPowerMult * synergyMult;

                  if (sk.id === 'frost_nova' && b.enemy) {
                    b.enemy.slowTimer = 3.0;
                  }

                  b.projectiles.push({
                    x: b.heroX + 48,
                    y: b.heroY + 12,
                    vx: 430,
                    color: sk.color,
                    size: 18,
                    damage: dmg,
                    isCrit,
                    type: sk.type === 'mag' ? 'lance' : 'slash',
                  });
                }
              }
            });

            // 敵の攻撃
            if (b.enemy) {
              const slowFactor = b.enemy.slowTimer > 0 ? 0.6 : 1.0;
              b.enemy.attackTimer += dt * slowFactor;
              if (b.enemy.attackTimer >= b.enemy.attackInterval) {
                b.enemy.attackTimer = 0;
                const dmg = Math.max(1, b.enemy.atk);
                b.hp -= dmg;
                b.screenShake = 0.12;
                b.floatingTexts.push({
                  id: Math.random(),
                  x: b.heroX + 18,
                  y: b.heroY - 6,
                  text: `-${dmg}`,
                  color: '#ef4444',
                  vy: -38,
                  life: 0.85,
                });

                if (b.hp <= 0) {
                  b.hp = 0;
                  finishAdventure(b);
                }
              }
            }
          }
        }

        b.projectiles.forEach((p: Projectile) => {
          p.x += p.vx * dt;
          if (b.enemy && p.x >= b.enemy.x) {
            dealDamageToEnemy(b, p.damage, p.isCrit, p.color);
            p.x = 9999;
          }
        });
        b.projectiles = b.projectiles.filter((p: Projectile) => p.x < 600);

        b.particles.forEach((pt: Particle) => {
          pt.x += pt.vx * dt;
          pt.y += pt.vy * dt;
          pt.life -= dt;
        });
        b.particles = b.particles.filter((pt: Particle) => pt.life > 0);

        b.floatingTexts.forEach((ft: FloatingText) => {
          ft.y += ft.vy * dt;
          ft.life -= dt;
        });
        b.floatingTexts = b.floatingTexts.filter((ft: FloatingText) => ft.life > 0);
      }

      // ==========================================
      // Canvas 描画
      // ==========================================
      const canvas = canvasRef.current;
      if (canvas && b) {
        const ctx = canvas.getContext('2d');
        if (ctx) {
          ctx.imageSmoothingEnabled = false;
          const W = canvas.width;
          const H = canvas.height;

          ctx.save();
          if (b.screenShake > 0) {
            ctx.translate((Math.random() - 0.5) * 6, (Math.random() - 0.5) * 6);
          }

          // 1. ステージ別パララックス背景
          ctx.fillStyle = stage.skyTop;
          ctx.fillRect(0, 0, W, H);
          ctx.fillStyle = stage.skyMid;
          ctx.fillRect(0, 42, W, 90);

          // 三日月＆星
          ctx.fillStyle = '#fef08a';
          ctx.fillRect(385, 24, 22, 22);
          ctx.fillStyle = stage.skyTop;
          ctx.fillRect(379, 20, 14, 14);

          // 遠景の山並み
          ctx.fillStyle = '#172554';
          for (let i = -1; i < 6; i++) {
            const mx = Math.floor(i * 110 - ((b.scrollX * 0.2) % 110));
            ctx.beginPath();
            ctx.moveTo(mx, 162);
            ctx.lineTo(mx + 55, 84);
            ctx.lineTo(mx + 110, 162);
            ctx.fill();
          }

          // 中景オブジェクト（ステージ別）
          for (let i = -1; i < 8; i++) {
            const tx = Math.floor(i * 80 - ((b.scrollX * 0.55) % 80));
            if (save.selectedStage === 'forest') {
              ctx.fillStyle = '#14532d';
              ctx.fillRect(tx + 12, 108, 24, 55);
              ctx.fillStyle = '#166534';
              ctx.fillRect(tx + 6, 118, 36, 30);
              ctx.fillStyle = '#451a03';
              ctx.fillRect(tx + 20, 154, 8, 25);
            } else if (save.selectedStage === 'valley') {
              ctx.fillStyle = '#0369a1';
              ctx.fillRect(tx + 14, 105, 16, 70);
              ctx.fillStyle = '#bae6fd';
              ctx.fillRect(tx + 18, 95, 8, 80);
            } else {
              ctx.fillStyle = '#3f3f46';
              ctx.fillRect(tx + 14, 96, 18, 82);
              ctx.fillStyle = '#7f1d1d';
              ctx.fillRect(tx + 18, 112, 10, 20);
            }
          }

          // 地面タイル
          ctx.fillStyle = stage.groundBase;
          ctx.fillRect(0, 178, W, 56);
          ctx.fillStyle = stage.groundTop;
          ctx.fillRect(0, 176, W, 6);
          for (let i = -1; i < 20; i++) {
            const gx = Math.floor(i * 32 - (b.scrollX % 32));
            ctx.fillStyle = 'rgba(255,255,255,0.12)';
            ctx.fillRect(gx, 186, 16, 7);
            ctx.fillStyle = 'rgba(0,0,0,0.25)';
            ctx.fillRect(gx + 8, 202, 14, 6);
          }

          // 2. 20x20 主人公ヒロイン描画
          const bobY = Math.sin(b.walkCycle) * 2;
          const lungeX = b.attackAnim > 0 ? 8 : 0;
          const hx = b.heroX + lungeX;
          const hy = b.heroY - 40 + bobY;

          ctx.fillStyle = 'rgba(0,0,0,0.45)';
          ctx.fillRect(hx + 10, b.heroY + 12, 38, 6);

          drawPixelMatrix(ctx, HERO_20_SPRITE, hx, hy, 3, false, false);

          // クラス別武器スプライト
          const wx = hx + 48 + (b.attackAnim > 0 ? 6 : 0);
          const wy = hy + 22 - (b.attackAnim > 0 ? 4 : 0);
          if (save.selectedClass === 'swordsman') {
            ctx.fillStyle = '#fbbf24';
            ctx.fillRect(wx, wy + 8, 12, 4);
            ctx.fillStyle = '#f8fafc';
            ctx.fillRect(wx + 4, wy - 16, 4, 24);
            ctx.fillStyle = '#38bdf8';
            ctx.fillRect(wx + 5, wy + 8, 2, 2);
          } else if (save.selectedClass === 'mage') {
            ctx.fillStyle = '#92400e';
            ctx.fillRect(wx + 4, wy - 12, 3, 30);
            ctx.fillStyle = '#38bdf8';
            ctx.fillRect(wx + 1, wy - 18, 9, 9);
            ctx.fillStyle = '#ffffff';
            ctx.fillRect(wx + 4, wy - 15, 3, 3);
          } else {
            ctx.fillStyle = '#c084fc';
            ctx.fillRect(wx, wy + 8, 12, 4);
            ctx.fillStyle = '#7dd3fc';
            ctx.fillRect(wx + 4, wy - 16, 4, 24);
          }

          // 3. 敵キャラクター描画
          if (b.enemy) {
            const ex = b.enemy.x;
            const ey = b.enemy.y - (b.enemy.isBoss ? 44 : 28);
            const scale = b.enemy.isBoss ? 4 : 3;
            const sprite =
              b.enemy.type === 'boss'
                ? BOSS_SPRITE
                : b.enemy.type === 'slime'
                ? SLIME_SPRITE
                : b.enemy.type === 'goblin'
                ? GOBLIN_SPRITE
                : b.enemy.type === 'wolf'
                ? WOLF_SPRITE
                : SKELETON_SPRITE;

            ctx.fillStyle = 'rgba(0,0,0,0.45)';
            ctx.fillRect(ex + 6, b.enemy.y + 12, b.enemy.isBoss ? 48 : 34, 6);

            drawPixelMatrix(ctx, sprite, ex, ey, scale, true, b.enemy.hitFlash > 0);

            if (b.enemy.slowTimer > 0) {
              ctx.fillStyle = 'rgba(56, 189, 248, 0.35)';
              ctx.fillRect(ex, ey, 16 * scale, 16 * scale);
            }

            const barW = b.enemy.isBoss ? 68 : 48;
            const hpPct = Math.max(0, b.enemy.hp / b.enemy.maxHp);
            ctx.fillStyle = '#0f172a';
            ctx.fillRect(ex - 2, ey - 14, barW + 4, 8);
            ctx.fillStyle = b.enemy.isBoss ? '#f97316' : '#ef4444';
            ctx.fillRect(ex, ey - 12, Math.floor(barW * hpPct), 4);
          }

          // 4. 斬撃・魔法弾描画
          b.projectiles.forEach((p: Projectile) => {
            ctx.fillStyle = p.color;
            if (p.type === 'slash') {
              ctx.fillRect(p.x, p.y - p.size / 2, 6, p.size);
              ctx.fillRect(p.x + 6, p.y - p.size / 3, 4, (p.size * 2) / 3);
            } else {
              ctx.fillRect(p.x - p.size / 2, p.y - p.size / 2, p.size, p.size);
              ctx.fillStyle = '#ffffff';
              ctx.fillRect(p.x - 2, p.y - 2, 4, 4);
            }
          });

          // 5. パーティクル
          b.particles.forEach((pt: Particle) => {
            ctx.fillStyle = pt.color;
            ctx.fillRect(Math.floor(pt.x), Math.floor(pt.y), pt.size, pt.size);
          });

          // 6. ダメージ数値
          b.floatingTexts.forEach((ft: FloatingText) => {
            ctx.font = ft.isCrit ? 'bold 16px "DotGothic16", monospace' : '13px "DotGothic16", monospace';
            ctx.fillStyle = '#000000';
            ctx.fillText(ft.text, Math.floor(ft.x) + 1, Math.floor(ft.y) + 1);
            ctx.fillStyle = ft.color;
            ctx.fillText(ft.text, Math.floor(ft.x), Math.floor(ft.y));
          });

          ctx.restore();
        }
      }

      hudSyncTimer += rawDt;
      if (hudSyncTimer >= 0.08 && b) {
        hudSyncTimer = 0;
        setHudState({
          hp: Math.max(0, Math.round(b.hp)),
          maxHp: b.maxHp,
          xp: b.xp,
          maxXp: b.maxXp,
          level: b.level,
          kills: b.kills,
          gold: b.goldEarned,
          crystals: b.crystalsEarned,
          potions: b.potions,
          maxPotions: b.maxPotions,
          skillCds: { ...b.skillCds },
          logs: [...b.logs],
        });
      }

      animId = requestAnimationFrame(loop);
    };

    animId = requestAnimationFrame(loop);
    return () => cancelAnimationFrame(animId);
  }, [mode, gameSpeed, save.selectedClass, save.selectedStage, save.equippedSkills, triggerLevelUp, finishAdventure]);

  // ==========================================
  // 9. 拠点画面のアクション関数
  // ==========================================
  const handleEquipItem = (item: Equipment) => {
    setSave((prev) => {
      const currentEquipped = prev.equipped[item.slot];
      const newInv = prev.inventory.filter((i) => i.id !== item.id);
      if (currentEquipped) newInv.unshift(currentEquipped);
      return {
        ...prev,
        equipped: { ...prev.equipped, [item.slot]: item },
        inventory: newInv,
      };
    });
    setSelectedInvItem(null);
    showToast(`「${item.name}」を装備した！`);
  };

  const handleSalvageItem = (item: Equipment) => {
    const gainMap: Record<Rarity, number> = {
      Common: 3,
      Magic: 7,
      Rare: 15,
      Epic: 32,
      Legendary: 75,
    };
    const gain = gainMap[item.rarity];
    setSave((prev) => ({
      ...prev,
      stones: prev.stones + gain,
      inventory: prev.inventory.filter((i) => i.id !== item.id),
    }));
    if (selectedInvItem?.id === item.id) setSelectedInvItem(null);
    showToast(`分解完了！強化石 +${gain}`);
  };

  const handleBulkSalvageLow = () => {
    const targets = save.inventory.filter((i) => i.rarity === 'Common' || i.rarity === 'Magic');
    if (targets.length === 0) {
      showToast('一括分解できるCommon/Magic装備がない！');
      return;
    }
    const totalGain = targets.reduce((acc, i) => acc + (i.rarity === 'Common' ? 3 : 7), 0);
    setSave((prev) => ({
      ...prev,
      stones: prev.stones + totalGain,
      inventory: prev.inventory.filter((i) => i.rarity !== 'Common' && i.rarity !== 'Magic'),
    }));
    if (selectedInvItem && (selectedInvItem.rarity === 'Common' || selectedInvItem.rarity === 'Magic')) {
      setSelectedInvItem(null);
    }
    showToast(`${targets.length}個を一括分解！強化石 +${totalGain}`);
  };

  const handleUpgradeEquipped = (slot: SlotType) => {
    const item = save.equipped[slot];
    if (!item) return;
    const cost = (item.plus + 1) * 10;
    if (save.stones < cost) {
      showToast('強化石が足りない！');
      return;
    }
    setSave((prev) => ({
      ...prev,
      stones: prev.stones - cost,
      equipped: {
        ...prev.equipped,
        [slot]: { ...item, plus: item.plus + 1 },
      },
    }));
    showToast(`${item.name} が +${item.plus + 1} に強化された！`);
  };

  const handleBaseUpgrade = (key: keyof SaveData['upgrades']) => {
    const lv = save.upgrades[key];
    const cost = (lv + 1) * 45;
    if (save.gold < cost) {
      showToast('ゴールドが足りない！');
      return;
    }
    setSave((prev) => ({
      ...prev,
      gold: prev.gold - cost,
      upgrades: { ...prev.upgrades, [key]: lv + 1 },
    }));
    showToast('基礎ステータスを強化した！');
  };

  const handleUnlockOrToggleSkill = (sk: SkillDef) => {
    const unlocked = save.unlockedSkills.includes(sk.id);
    if (!unlocked) {
      if (save.crystals < sk.unlockCost) {
        showToast('クリスタルが足りない！');
        return;
      }
      setSave((prev) => ({
        ...prev,
        crystals: prev.crystals - sk.unlockCost,
        unlockedSkills: [...prev.unlockedSkills, sk.id],
      }));
      showToast(`新スキル「${sk.name}」を解放した！`);
      return;
    }

    const equipped = save.equippedSkills.includes(sk.id);
    if (equipped) {
      if (save.equippedSkills.length <= 1) {
        showToast('最低1つはスキルをセットしよう');
        return;
      }
      setSave((prev) => ({
        ...prev,
        equippedSkills: prev.equippedSkills.filter((id) => id !== sk.id),
      }));
    } else {
      if (save.equippedSkills.length >= 3) {
        showToast('セットできるスキルは最大3つまで！');
        return;
      }
      setSave((prev) => ({
        ...prev,
        equippedSkills: [...prev.equippedSkills, sk.id],
      }));
    }
  };

  const handleClaimAchievement = (ach: Achievement) => {
    if (save.claimedAchievements.includes(ach.id)) return;
    if (save.stats[ach.statKey] < ach.target) return;
    setSave((prev) => ({
      ...prev,
      gold: prev.gold + ach.rewardGold,
      crystals: prev.crystals + ach.rewardCrystal,
      claimedAchievements: [...prev.claimedAchievements, ach.id],
    }));
    showToast(`実績報酬受取！+${ach.rewardGold}G / +${ach.rewardCrystal}クリスタル`);
  };

  const computedStats = computeTotalStats(save);

  // ==========================================
  // 10. UI レンダリング (100% ピクセルアートUI)
  // ==========================================
  return (
    <div className="min-h-screen bg-[#0b0f19] text-slate-100 select-none flex flex-col items-center p-2 sm:p-4">
      <style>{`
        @import url('https://fonts.googleapis.com/css2?family=DotGothic16&family=Press+Start+2P&display=swap');
        body, * {
          font-family: 'DotGothic16', monospace !important;
        }
        canvas {
          image-rendering: pixelated;
          image-rendering: crisp-edges;
        }
        .pixel-box {
          background-color: #131a2a;
          border: 3px solid #475569;
          box-shadow: 0 4px 0 #090d16, inset 0 2px 0 rgba(255,255,255,0.08);
        }
        .pixel-btn {
          border: 2px solid #94a3b8;
          box-shadow: 0 3px 0 #0f172a;
          transition: transform 0.05s;
        }
        .pixel-btn:active {
          transform: translateY(2px);
          box-shadow: 0 1px 0 #0f172a;
        }
      `}</style>

      {/* トースト通知 */}
      {toastMsg && (
        <div className="fixed top-4 z-50 bg-purple-900 border-2 border-purple-300 px-4 py-2 text-sm text-white shadow-lg flex items-center gap-2">
          <PixelIcon name="star" size={14} />
          <span>{toastMsg}</span>
        </div>
      )}

      {/* ヘッダー：所持リソースバー */}
      <header className="w-full max-w-4xl pixel-box p-3 mb-3 flex flex-wrap items-center justify-between gap-2">
        <div className="flex items-center gap-2">
          <PixelIcon name="ice" size={20} />
          <span className="text-purple-300 text-base sm:text-xl font-bold tracking-wider">
            銀翼の精霊譚 -PIXEL ROGUE-
          </span>
          <span className="text-xs bg-slate-800 border border-slate-600 px-2 py-0.5 text-slate-300 flex items-center gap-1">
            <PixelIcon name="skull" size={12} />
            最高: {save.stats.maxWave}
          </span>
        </div>

        <div className="flex items-center gap-2.5 text-xs sm:text-sm">
          <div className="bg-slate-900 border border-yellow-600/70 px-2.5 py-1 text-yellow-300 flex items-center gap-1.5">
            <PixelIcon name="gold" size={14} />
            <span>{save.gold} G</span>
          </div>
          <div className="bg-slate-900 border border-cyan-500/70 px-2.5 py-1 text-cyan-300 flex items-center gap-1.5">
            <PixelIcon name="crystal" size={14} />
            <span>{save.crystals}</span>
          </div>
          <div className="bg-slate-900 border border-orange-500/70 px-2.5 py-1 text-orange-300 flex items-center gap-1.5">
            <PixelIcon name="stone" size={14} />
            <span>{save.stones}</span>
          </div>
        </div>
      </header>

      {/* ==========================================
          画面1: 拠点画面 (TOWN)
         ========================================== */}
      {mode === 'town' && (
        <main className="w-full max-w-4xl flex flex-col gap-3">
          {/* 上段：キャラクター＆クラス＆ステージ選択＋出撃 */}
          <div className="pixel-box p-4 grid grid-cols-1 md:grid-cols-12 gap-4 items-center">
            {/* キャラプレビュー＆ステータス */}
            <div className="md:col-span-5 flex items-center gap-3.5 bg-slate-900/80 p-3 border-2 border-slate-700">
              <TownHeroPreview selectedClass={save.selectedClass} />
              <div className="text-xs space-y-1 flex-1">
                <div className="text-purple-300 font-bold text-sm">リア (銀髪の精霊使い)</div>
                <div className="text-slate-400 flex items-center gap-1">
                  <span>職業:</span>
                  <PixelIcon name={CLASS_INFO[save.selectedClass].icon} size={13} />
                  <span style={{ color: CLASS_INFO[save.selectedClass].color }} className="font-bold">
                    {CLASS_INFO[save.selectedClass].name}
                  </span>
                </div>
                <div className="grid grid-cols-2 gap-x-2 gap-y-0.5 pt-1 text-slate-200">
                  <div className="flex items-center gap-1">
                    <PixelIcon name="heart" size={11} /> HP: {computedStats.maxHp}
                  </div>
                  <div className="flex items-center gap-1">
                    <PixelIcon name="sword" size={11} /> 物理: {computedStats.atk}
                  </div>
                  <div className="flex items-center gap-1">
                    <PixelIcon name="wand" size={11} /> 魔力: {computedStats.mag}
                  </div>
                  <div className="flex items-center gap-1">
                    <PixelIcon name="star" size={11} /> 会心: {computedStats.crit}%
                  </div>
                  <div className="flex items-center gap-1">
                    <PixelIcon name="clock" size={11} /> 短縮: {computedStats.cdr}%
                  </div>
                  <div className="flex items-center gap-1">
                    <PixelIcon name="potion" size={11} /> 薬瓶: {computedStats.maxPotions}個
                  </div>
                </div>
              </div>
            </div>

            {/* クラス＆ステージ切り替え */}
            <div className="md:col-span-4 space-y-2">
              <div className="text-[11px] text-slate-400">▼ 戦闘クラス選択</div>
              <div className="grid grid-cols-3 gap-1.5">
                {(['swordsman', 'mage', 'spellblade'] as ClassType[]).map((clsKey) => {
                  const info = CLASS_INFO[clsKey];
                  const active = save.selectedClass === clsKey;
                  return (
                    <button
                      key={clsKey}
                      onClick={() => setSave((p) => ({ ...p, selectedClass: clsKey }))}
                      className={`pixel-btn py-1.5 px-1 text-center text-xs flex flex-col items-center gap-1 cursor-pointer ${
                        active
                          ? 'bg-purple-800 border-purple-300 text-white'
                          : 'bg-slate-800 border-slate-600 text-slate-300 hover:bg-slate-700'
                      }`}
                    >
                      <PixelIcon name={info.icon} size={14} />
                      <span className="font-bold">{info.name}</span>
                    </button>
                  );
                })}
              </div>

              <div className="text-[11px] text-slate-400 pt-1">▼ 出撃ステージ選択</div>
              <div className="grid grid-cols-3 gap-1.5">
                {(['forest', 'valley', 'castle'] as StageId[]).map((stId) => {
                  const st = STAGE_INFO[stId];
                  const active = save.selectedStage === stId;
                  return (
                    <button
                      key={stId}
                      onClick={() => setSave((p) => ({ ...p, selectedStage: stId }))}
                      className={`pixel-btn py-1.5 px-1 text-center text-[11px] cursor-pointer ${
                        active
                          ? 'bg-cyan-900 border-cyan-300 text-white font-bold'
                          : 'bg-slate-800 border-slate-600 text-slate-400 hover:bg-slate-700'
                      }`}
                    >
                      {st.name.split(' ')[1]}
                    </button>
                  );
                })}
              </div>
              <p className="text-[11px] text-slate-300 bg-slate-900/70 p-1.5 border border-slate-700 leading-snug">
                {STAGE_INFO[save.selectedStage].desc}
              </p>
            </div>

            {/* 冒険に出るボタン */}
            <div className="md:col-span-3 flex flex-col justify-center">
              <button
                onClick={startAdventure}
                className="pixel-btn w-full py-4 bg-gradient-to-b from-purple-600 to-indigo-800 border-purple-300 hover:from-purple-500 hover:to-indigo-700 text-white font-bold text-base tracking-wider cursor-pointer flex items-center justify-center gap-2"
              >
                <PixelIcon name="play" size={18} />
                <span>冒険に出る</span>
              </button>
              <div className="text-[11px] text-center text-slate-400 mt-1.5">
                セット中スキル: {save.equippedSkills.length}/3
              </div>
            </div>
          </div>

          {/* ナビゲーションタブ */}
          <div className="grid grid-cols-4 gap-2">
            {[
              { id: 'equip', label: '装備・鍛冶', icon: 'bag' as PixelIconName },
              { id: 'upgrade', label: '基礎強化', icon: 'anvil' as PixelIconName },
              { id: 'skills', label: '魔導書', icon: 'scroll' as PixelIconName },
              { id: 'achievements', label: '実績', icon: 'trophy' as PixelIconName },
            ].map((t) => (
              <button
                key={t.id}
                onClick={() => setTownTab(t.id as any)}
                className={`pixel-btn py-2.5 text-xs sm:text-sm font-bold flex items-center justify-center gap-1.5 cursor-pointer ${
                  townTab === t.id
                    ? 'bg-slate-700 border-purple-300 text-purple-200'
                    : 'bg-slate-900 border-slate-700 text-slate-400 hover:text-slate-200'
                }`}
              >
                <PixelIcon name={t.icon} size={15} />
                <span>{t.label}</span>
              </button>
            ))}
          </div>

          {/* タブ1: ディアブロ風装備厳選 & 鍛冶強化 */}
          {townTab === 'equip' && (
            <div className="pixel-box p-4 grid grid-cols-1 md:grid-cols-12 gap-4">
              {/* 左：現在の装備スロット */}
              <div className="md:col-span-6 space-y-2">
                <div className="text-sm font-bold text-purple-300 border-b border-slate-700 pb-1 flex items-center gap-1.5">
                  <PixelIcon name="shield" size={14} />
                  <span>装備中（強化石で＋強化可能）</span>
                </div>
                {(['weapon', 'armor', 'head', 'accessory'] as SlotType[]).map((slot) => {
                  const eq = save.equipped[slot];
                  const upgCost = eq ? (eq.plus + 1) * 10 : 0;
                  return (
                    <div
                      key={slot}
                      className={`p-2.5 border-2 ${
                        eq ? RARITY_BG[eq.rarity] : 'border-slate-700 bg-slate-900/50'
                      } flex justify-between items-start gap-2`}
                    >
                      <div className="text-xs space-y-1">
                        <div className="text-slate-400">[{SLOT_LABELS[slot]}]</div>
                        {eq ? (
                          <>
                            <div
                              style={{ color: RARITY_COLORS[eq.rarity] }}
                              className="font-bold text-sm flex items-center gap-1.5"
                            >
                              <PixelIcon name={eq.icon} size={14} />
                              <span>
                                {eq.name} {eq.plus > 0 && `+${eq.plus}`}
                              </span>
                            </div>
                            <div className="text-slate-200">
                              基礎: {eq.baseStat.stat.toUpperCase()} +
                              {Math.round(eq.baseStat.value * (1 + eq.plus * 0.15))}
                            </div>
                            <div className="flex flex-wrap gap-x-3 text-cyan-300">
                              {eq.affixes.map((a, idx) => (
                                <span key={idx}>
                                  {a.label}+{a.value}
                                  {a.isPercent ? '%' : ''}
                                </span>
                              ))}
                            </div>
                            {eq.legendaryEffect && (
                              <div className="text-orange-300 text-[11px]">{eq.legendaryEffect}</div>
                            )}
                          </>
                        ) : (
                          <div className="text-slate-500">未装備</div>
                        )}
                      </div>

                      {eq && (
                        <button
                          onClick={() => handleUpgradeEquipped(slot)}
                          className="pixel-btn px-2 py-1 bg-purple-900 border-purple-400 text-[11px] text-purple-100 shrink-0 flex items-center gap-1 cursor-pointer"
                        >
                          <span>強化 ({upgCost}</span>
                          <PixelIcon name="stone" size={11} />
                          <span>)</span>
                        </button>
                      )}
                    </div>
                  );
                })}
              </div>

              {/* 右：インベントリ（ドロップ品一覧） */}
              <div className="md:col-span-6 space-y-2">
                <div className="flex justify-between items-center border-b border-slate-700 pb-1">
                  <span className="text-sm font-bold text-yellow-300 flex items-center gap-1.5">
                    <PixelIcon name="bag" size={14} />
                    <span>バッグ ({save.inventory.length}/45)</span>
                  </span>
                  <button
                    onClick={handleBulkSalvageLow}
                    className="pixel-btn px-2 py-0.5 bg-rose-950 border-rose-500 text-[11px] text-rose-200 cursor-pointer"
                  >
                    低レア一括分解
                  </button>
                </div>

                {save.inventory.length === 0 ? (
                  <div className="text-xs text-slate-500 py-10 text-center border border-dashed border-slate-700">
                    まだドロップ品がありません。冒険に出て装備を集めよう！
                  </div>
                ) : (
                  <div className="max-h-56 overflow-y-auto space-y-1.5 pr-1">
                    {save.inventory.map((item) => (
                      <div
                        key={item.id}
                        onClick={() => setSelectedInvItem(item)}
                        className={`p-2 border cursor-pointer flex justify-between items-center text-xs ${
                          selectedInvItem?.id === item.id
                            ? 'border-white bg-slate-800'
                            : 'border-slate-700 bg-slate-900/80 hover:border-slate-500'
                        }`}
                      >
                        <div className="flex items-center gap-1.5">
                          <PixelIcon name={item.icon} size={14} />
                          <span className="text-slate-400">[{SLOT_LABELS[item.slot]}]</span>
                          <span style={{ color: RARITY_COLORS[item.rarity] }} className="font-bold">
                            {item.name}
                          </span>
                        </div>
                        <div className="text-slate-300">
                          {item.baseStat.stat.toUpperCase()}+{item.baseStat.value}
                        </div>
                      </div>
                    ))}
                  </div>
                )}

                {/* 選択中アイテムの詳細＆装備中との比較パネル */}
                {selectedInvItem && (
                  <div className={`p-3 border-2 ${RARITY_BG[selectedInvItem.rarity]} space-y-2 text-xs`}>
                    <div className="flex justify-between items-center">
                      <span
                        style={{ color: RARITY_COLORS[selectedInvItem.rarity] }}
                        className="font-bold text-sm flex items-center gap-1.5"
                      >
                        <PixelIcon name={selectedInvItem.icon} size={15} />
                        <span>{selectedInvItem.name}</span>
                      </span>
                      <span className="text-slate-400">Lv.{selectedInvItem.level}</span>
                    </div>

                    <div className="flex justify-between text-slate-200">
                      <span>
                        基礎: {selectedInvItem.baseStat.stat.toUpperCase()} +
                        {selectedInvItem.baseStat.value}
                      </span>
                      {save.equipped[selectedInvItem.slot] && (
                        <span className="text-slate-400">
                          (装備中: {save.equipped[selectedInvItem.slot]!.baseStat.stat.toUpperCase()} +
                          {save.equipped[selectedInvItem.slot]!.baseStat.value})
                        </span>
                      )}
                    </div>

                    <div className="space-y-0.5 text-cyan-300">
                      {selectedInvItem.affixes.map((af, idx) => (
                        <div key={idx}>
                          ・{af.label} +{af.value}
                          {af.isPercent ? '%' : ''}
                        </div>
                      ))}
                    </div>
                    {selectedInvItem.legendaryEffect && (
                      <div className="text-orange-300">{selectedInvItem.legendaryEffect}</div>
                    )}
                    <div className="flex gap-2 pt-1.5">
                      <button
                        onClick={() => handleEquipItem(selectedInvItem)}
                        className="pixel-btn flex-1 py-1.5 bg-emerald-800 border-emerald-400 text-white font-bold cursor-pointer"
                      >
                        装備する
                      </button>
                      <button
                        onClick={() => handleSalvageItem(selectedInvItem)}
                        className="pixel-btn flex-1 py-1.5 bg-rose-900 border-rose-400 text-white flex items-center justify-center gap-1 cursor-pointer"
                      >
                        <span>分解する (</span>
                        <PixelIcon name="stone" size={12} />
                        <span>へ)</span>
                      </button>
                    </div>
                  </div>
                )}
              </div>
            </div>
          )}

          {/* タブ2: 基礎ステータス永続強化 */}
          {townTab === 'upgrade' && (
            <div className="pixel-box p-4 space-y-3">
              <div className="text-sm text-yellow-300 font-bold flex items-center gap-1.5">
                <PixelIcon name="gold" size={15} />
                <span>ゴールドを消費して基礎能力を永続強化（全クラス共通）</span>
              </div>
              <div className="grid grid-cols-1 sm:grid-cols-2 gap-3">
                {[
                  { key: 'hp' as const, label: '基礎最大HP +25', icon: 'heart' as PixelIconName },
                  { key: 'atk' as const, label: '基礎物理攻撃 +3', icon: 'sword' as PixelIconName },
                  { key: 'mag' as const, label: '基礎魔法攻撃 +3', icon: 'wand' as PixelIconName },
                  { key: 'potion' as const, label: 'ポーション所持数 +1', icon: 'potion' as PixelIconName },
                  { key: 'dropRate' as const, label: '装備ドロップ率 +3%', icon: 'bag' as PixelIconName },
                ].map((u) => {
                  const lv = save.upgrades[u.key];
                  const cost = (lv + 1) * 45;
                  return (
                    <div
                      key={u.key}
                      className="bg-slate-900 border-2 border-slate-700 p-3 flex justify-between items-center"
                    >
                      <div className="flex items-center gap-2.5">
                        <PixelIcon name={u.icon} size={20} />
                        <div>
                          <div className="font-bold text-sm">{u.label}</div>
                          <div className="text-xs text-slate-400">現在 Lv.{lv}</div>
                        </div>
                      </div>
                      <button
                        onClick={() => handleBaseUpgrade(u.key)}
                        className="pixel-btn px-3 py-2 bg-yellow-700 border-yellow-300 text-xs font-bold text-white flex items-center gap-1 cursor-pointer"
                      >
                        <span>強化 ({cost}</span>
                        <PixelIcon name="gold" size={12} />
                        <span>)</span>
                      </button>
                    </div>
                  );
                })}
              </div>
            </div>
          )}

          {/* タブ3: スキル解放 & 装備セット */}
          {townTab === 'skills' && (
            <div className="pixel-box p-4 space-y-3">
              <div className="flex justify-between items-center">
                <span className="text-sm font-bold text-cyan-300 flex items-center gap-1.5">
                  <PixelIcon name="scroll" size={15} />
                  <span>魔導書：スキル解放＆セット（適性クラスは威力+15%）</span>
                </span>
                <span className="text-xs text-slate-300">
                  装備中: {save.equippedSkills.length} / 3
                </span>
              </div>
              <div className="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                {ALL_SKILLS.map((sk) => {
                  const unlocked = save.unlockedSkills.includes(sk.id);
                  const equipped = save.equippedSkills.includes(sk.id);
                  return (
                    <div
                      key={sk.id}
                      className={`p-3 border-2 ${
                        equipped
                          ? 'border-cyan-400 bg-cyan-950/40'
                          : unlocked
                          ? 'border-slate-600 bg-slate-900'
                          : 'border-slate-800 bg-slate-950/80 opacity-85'
                      } flex flex-col justify-between gap-2`}
                    >
                      <div>
                        <div className="flex justify-between items-center">
                          <span
                            className="font-bold text-sm flex items-center gap-1.5"
                            style={{ color: sk.color }}
                          >
                            <PixelIcon name={sk.icon} size={15} />
                            <span>{sk.name}</span>
                          </span>
                          <div className="flex items-center gap-1.5 text-[11px]">
                            {sk.synergy && (
                              <span className="bg-slate-800 border border-slate-600 px-1.5 py-0.5 text-slate-300">
                                {CLASS_INFO[sk.synergy].name}適性
                              </span>
                            )}
                            <span className="text-slate-400">CT:{sk.cd}s</span>
                          </div>
                        </div>
                        <p className="text-xs text-slate-300 mt-1">{sk.desc}</p>
                      </div>
                      <button
                        onClick={() => handleUnlockOrToggleSkill(sk)}
                        className={`pixel-btn py-1.5 text-xs font-bold flex items-center justify-center gap-1 cursor-pointer ${
                          !unlocked
                            ? 'bg-cyan-800 border-cyan-300 text-white'
                            : equipped
                            ? 'bg-purple-800 border-purple-300 text-white'
                            : 'bg-slate-700 border-slate-400 text-slate-200'
                        }`}
                      >
                        {!unlocked ? (
                          <>
                            <span>クリスタル {sk.unlockCost}</span>
                            <PixelIcon name="crystal" size={12} />
                            <span>で解放</span>
                          </>
                        ) : equipped ? (
                          '★ セット中（クリックで外す）'
                        ) : (
                          'セットする'
                        )}
                      </button>
                    </div>
                  );
                })}
              </div>
            </div>
          )}

          {/* タブ4: 実績 */}
          {townTab === 'achievements' && (
            <div className="pixel-box p-4 space-y-2.5">
              <div className="text-sm font-bold text-amber-300 flex items-center gap-1.5">
                <PixelIcon name="trophy" size={15} />
                <span>冒険の記録・実績（達成で報酬受取）</span>
              </div>
              {ACHIEVEMENTS.map((ach) => {
                const cur = save.stats[ach.statKey];
                const done = cur >= ach.target;
                const claimed = save.claimedAchievements.includes(ach.id);
                return (
                  <div
                    key={ach.id}
                    className={`p-3 border-2 flex justify-between items-center text-xs ${
                      done ? 'border-amber-400 bg-amber-950/30' : 'border-slate-700 bg-slate-900'
                    }`}
                  >
                    <div className="flex items-center gap-2.5">
                      <PixelIcon name={done ? 'trophy' : 'skull'} size={18} />
                      <div>
                        <div className="font-bold text-sm text-white">{ach.title}</div>
                        <div className="text-slate-400">{ach.desc}</div>
                        <div className="text-amber-300 mt-0.5 flex items-center gap-2">
                          <span>報酬:</span>
                          <span className="flex items-center gap-0.5">
                            <PixelIcon name="gold" size={11} /> {ach.rewardGold}G
                          </span>
                          <span className="flex items-center gap-0.5">
                            <PixelIcon name="crystal" size={11} /> {ach.rewardCrystal}
                          </span>
                        </div>
                      </div>
                    </div>

                    <div>
                      {claimed ? (
                        <span className="text-slate-400 font-bold">受取済</span>
                      ) : done ? (
                        <button
                          onClick={() => handleClaimAchievement(ach)}
                          className="pixel-btn px-3 py-1.5 bg-amber-600 border-amber-200 text-white font-bold cursor-pointer"
                        >
                          報酬受取
                        </button>
                      ) : (
                        <span className="font-bold text-slate-300">
                          {Math.min(cur, ach.target)} / {ach.target}
                        </span>
                      )}
                    </div>
                  </div>
                );
              })}
            </div>
          )}
        </main>
      )}

      {/* ==========================================
          画面2: 冒険（オート戦闘）画面 (BATTLE)
         ========================================== */}
      {mode === 'battle' && (
        <main className="w-full max-w-4xl flex flex-col gap-3 relative">
          {/* 上部ステータス＆倍速スイッチ */}
          <div className="pixel-box p-3 flex flex-wrap items-center justify-between gap-2">
            <div className="flex items-center gap-3 text-xs sm:text-sm">
              <span className="bg-purple-900 border border-purple-400 px-2 py-0.5 font-bold">
                Lv.{hudState.level}
              </span>
              <span className="flex items-center gap-1">
                <PixelIcon name="skull" size={13} /> {hudState.kills}
              </span>
              <span className="text-yellow-300 flex items-center gap-1">
                <PixelIcon name="gold" size={13} /> +{hudState.gold}G
              </span>
              <span className="text-cyan-300 flex items-center gap-1">
                <PixelIcon name="crystal" size={13} /> +{hudState.crystals}
              </span>
            </div>

            <div className="flex items-center gap-1.5">
              {([1, 2, 3] as const).map((spd) => (
                <button
                  key={spd}
                  onClick={() => setGameSpeed(spd)}
                  className={`pixel-btn px-2.5 py-1 text-xs font-bold cursor-pointer ${
                    gameSpeed === spd
                      ? 'bg-amber-600 border-amber-200 text-white'
                      : 'bg-slate-800 border-slate-600 text-slate-300'
                  }`}
                >
                  {spd}x
                </button>
              ))}
              <button
                onClick={() => battleRef.current && finishAdventure(battleRef.current)}
                className="pixel-btn px-2.5 py-1 text-xs bg-slate-800 border-slate-500 text-slate-300 ml-2 cursor-pointer"
              >
                帰還
              </button>
            </div>
          </div>

          {/* ドット絵横スクロール戦闘Canvas */}
          <div className="pixel-box p-1 bg-black relative">
            <canvas
              ref={canvasRef}
              width={480}
              height={230}
              className="w-full h-auto block"
            />

            {/* ローグライク レベルアップ3択モーダル */}
            {levelUpChoices && (
              <div className="absolute inset-0 bg-black/85 flex flex-col items-center justify-center p-3 z-20">
                <div className="text-yellow-300 font-bold text-base sm:text-lg mb-2.5 tracking-wider flex items-center gap-2">
                  <PixelIcon name="star" size={18} />
                  <span>LEVEL UP! 強化を選択せよ</span>
                  <PixelIcon name="star" size={18} />
                </div>
                <div className="grid grid-cols-1 sm:grid-cols-3 gap-2.5 w-full max-w-2xl">
                  {levelUpChoices.map((ch) => (
                    <button
                      key={ch.id}
                      onClick={() => handleSelectChoice(ch)}
                      className="pixel-btn bg-slate-900 hover:bg-purple-950 border-purple-400 p-3 text-left flex flex-col justify-between gap-1.5 cursor-pointer"
                    >
                      <div className="text-sm font-bold text-purple-200 flex items-center gap-1.5">
                        <PixelIcon name={ch.icon} size={16} />
                        <span>{ch.title}</span>
                      </div>
                      <div className="text-xs text-slate-300">{ch.desc}</div>
                    </button>
                  ))}
                </div>
              </div>
            )}
          </div>

          {/* 下部：HP/XPゲージ・スキルCT・緊急ポーション */}
          <div className="pixel-box p-3 grid grid-cols-1 md:grid-cols-12 gap-3 items-center">
            <div className="md:col-span-5 space-y-2 text-xs">
              <div>
                <div className="flex justify-between mb-0.5">
                  <span className="text-emerald-300 font-bold flex items-center gap-1">
                    <PixelIcon name="heart" size={12} /> HP
                  </span>
                  <span>
                    {hudState.hp} / {hudState.maxHp}
                  </span>
                </div>
                <div className="w-full h-4 bg-slate-900 border border-slate-600 p-0.5">
                  <div
                    className="h-full bg-emerald-500 transition-all duration-100"
                    style={{ width: `${Math.min(100, (hudState.hp / hudState.maxHp) * 100)}%` }}
                  />
                </div>
              </div>

              <div>
                <div className="flex justify-between mb-0.5">
                  <span className="text-cyan-300 font-bold flex items-center gap-1">
                    <PixelIcon name="star" size={12} /> XP
                  </span>
                  <span>
                    {hudState.xp} / {hudState.maxXp}
                  </span>
                </div>
                <div className="w-full h-3 bg-slate-900 border border-slate-600 p-0.5">
                  <div
                    className="h-full bg-cyan-400 transition-all duration-100"
                    style={{ width: `${Math.min(100, (hudState.xp / hudState.maxXp) * 100)}%` }}
                  />
                </div>
              </div>
            </div>

            {/* オートスキルクールタイム状況 */}
            <div className="md:col-span-4 flex gap-2 justify-center">
              {save.equippedSkills.map((skId) => {
                const sk = ALL_SKILLS.find((s) => s.id === skId);
                if (!sk) return null;
                const cd = hudState.skillCds[skId] || 0;
                return (
                  <div
                    key={skId}
                    className="flex-1 bg-slate-900 border-2 border-slate-600 p-2 text-center flex flex-col items-center gap-0.5"
                  >
                    <PixelIcon name={sk.icon} size={18} />
                    <div className="text-[10px] truncate w-full text-slate-200">{sk.name}</div>
                    <div className="text-xs font-bold text-cyan-300">
                      {cd > 0 ? `${cd.toFixed(1)}s` : 'READY'}
                    </div>
                  </div>
                );
              })}
            </div>

            {/* 手動緊急ポーションボタン */}
            <div className="md:col-span-3">
              <button
                onClick={usePotion}
                disabled={hudState.potions <= 0 || hudState.hp >= hudState.maxHp}
                className={`pixel-btn w-full py-3 px-2 font-bold text-sm flex flex-col items-center justify-center ${
                  hudState.potions > 0
                    ? 'bg-emerald-800 border-emerald-300 hover:bg-emerald-700 text-white cursor-pointer'
                    : 'bg-slate-800 border-slate-700 text-slate-500 cursor-not-allowed'
                }`}
              >
                <span className="flex items-center gap-1.5">
                  <PixelIcon name="potion" size={16} />
                  <span>緊急ポーション</span>
                </span>
                <span className="text-xs font-normal mt-0.5">
                  残り {hudState.potions} / {hudState.maxPotions} 回
                </span>
              </button>
            </div>
          </div>

          {/* 戦闘ログ */}
          <div className="pixel-box p-2.5 bg-slate-950 text-xs space-y-1 text-slate-300">
            {hudState.logs.map((lg, i) => (
              <div key={i} className={i === 0 ? 'text-white font-bold' : 'text-slate-400'}>
                &gt; {lg}
              </div>
            ))}
          </div>
        </main>
      )}

      {/* ==========================================
          画面3: 冒険リザルト画面 (RESULT)
         ========================================== */}
      {mode === 'result' && lastResult && (
        <main className="w-full max-w-2xl pixel-box p-5 space-y-4 text-center">
          <div className="text-xl font-bold text-purple-300 tracking-wider flex items-center justify-center gap-2">
            <PixelIcon name="scroll" size={20} />
            <span>冒険の記録</span>
          </div>
          <div className="grid grid-cols-2 sm:grid-cols-4 gap-2 text-sm">
            <div className="bg-slate-900 border border-slate-700 p-2.5">
              <div className="text-xs text-slate-400">到達Lv</div>
              <div className="font-bold text-lg">Lv.{lastResult.levelReached}</div>
            </div>
            <div className="bg-slate-900 border border-slate-700 p-2.5">
              <div className="text-xs text-slate-400 flex items-center justify-center gap-1">
                <PixelIcon name="skull" size={12} /> 討伐数
              </div>
              <div className="font-bold text-lg">{lastResult.kills} 体</div>
            </div>
            <div className="bg-slate-900 border border-slate-700 p-2.5">
              <div className="text-xs text-slate-400 flex items-center justify-center gap-1">
                <PixelIcon name="gold" size={12} /> 獲得G
              </div>
              <div className="font-bold text-lg text-yellow-300">+{lastResult.gold} G</div>
            </div>
            <div className="bg-slate-900 border border-slate-700 p-2.5">
              <div className="text-xs text-slate-400 flex items-center justify-center gap-1">
                <PixelIcon name="crystal" size={12} /> クリスタル
              </div>
              <div className="font-bold text-lg text-cyan-300">+{lastResult.crystals}</div>
            </div>
          </div>

          <div className="text-left space-y-1.5">
            <div className="text-xs font-bold text-slate-300 flex items-center gap-1">
              <PixelIcon name="bag" size={13} />
              <span>獲得した装備ドロップ ({lastResult.loots.length}個):</span>
            </div>
            <div className="max-h-40 overflow-y-auto bg-slate-950 border border-slate-800 p-2 space-y-1 text-xs">
              {lastResult.loots.length === 0 ? (
                <div className="text-slate-500 text-center py-3">装備ドロップなし</div>
              ) : (
                lastResult.loots.map((item) => (
                  <div key={item.id} className="flex justify-between items-center">
                    <span
                      style={{ color: RARITY_COLORS[item.rarity] }}
                      className="font-bold flex items-center gap-1.5"
                    >
                      <PixelIcon name={item.icon} size={13} />
                      <span>
                        [{item.rarity}] {item.name}
                      </span>
                    </span>
                    <span className="text-slate-400">
                      {item.baseStat.stat.toUpperCase()}+{item.baseStat.value}
                    </span>
                  </div>
                ))
              )}
            </div>
          </div>

          <button
            onClick={() => setMode('town')}
            className="pixel-btn w-full py-3 bg-purple-800 border-purple-300 hover:bg-purple-700 text-white font-bold text-base cursor-pointer"
          >
            拠点へ戻る
          </button>
        </main>
      )}
    </div>
  );
}

// 拠点画面用のミニドット絵プレビューCanvas (20x20スプライト対応)
function TownHeroPreview({ selectedClass }: { selectedClass: ClassType }) {
  const ref = useRef<HTMLCanvasElement | null>(null);

  useEffect(() => {
    const canvas = ref.current;
    if (!canvas) return;
    const ctx = canvas.getContext('2d');
    if (!ctx) return;
    ctx.imageSmoothingEnabled = false;
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    drawPixelMatrix(ctx, HERO_20_SPRITE, 4, 8, 3, false, false);

    // 武器描画
    const wx = 54;
    const wy = 32;
    if (selectedClass === 'swordsman') {
      ctx.fillStyle = '#fbbf24';
      ctx.fillRect(wx, wy + 8, 12, 4);
      ctx.fillStyle = '#f8fafc';
      ctx.fillRect(wx + 4, wy - 16, 4, 24);
    } else if (selectedClass === 'mage') {
      ctx.fillStyle = '#92400e';
      ctx.fillRect(wx + 4, wy - 12, 3, 30);
      ctx.fillStyle = '#38bdf8';
      ctx.fillRect(wx + 1, wy - 18, 9, 9);
    } else {
      ctx.fillStyle = '#c084fc';
      ctx.fillRect(wx, wy + 8, 12, 4);
      ctx.fillStyle = '#7dd3fc';
      ctx.fillRect(wx + 4, wy - 16, 4, 24);
    }
  }, [selectedClass]);

  return (
    <canvas
      ref={ref}
      width={72}
      height={72}
      className="w-16 h-16 bg-slate-950 border-2 border-slate-600 shrink-0"
    />
  );
}
