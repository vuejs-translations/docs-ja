---
sidebar: false
ads: false
editLink: false
sponsors: false
---

<script setup>
import SponsorsGroup from '@theme/components/SponsorsGroup.vue'
import { load, data } from '@theme/components/sponsors'
import { onMounted } from 'vue'

onMounted(load)
</script>

# Vue.js のスポンサーになる {#become-a-vue-js-sponsor}

Vue.js は、MIT ライセンスのオープンソースプロジェクトで、完全に無料で使用できます。
このような大規模なエコシステムを維持し、プロジェクトの新機能を開発するために必要な膨大な労力は、スポンサーの寛大な財政的支援によってのみ持続可能なものとなっています。

## 支援方法 {#how-to-sponsor}

スポンサーシップは [GitHub Sponsors](https://github.com/sponsors/yyx990803) または [OpenCollective](https://opencollective.com/vuejs) から行えます。請求書は、GitHub の支払いシステムから入手できます。毎月の継続的なスポンサーシップと、一度だけの寄付の両方を受け付けています。定期的なスポンサーシップの場合、[スポンサーシップのティア](#tier-benefits)で指定されているように、ロゴを配置する権利があります。

ティア、決済ロジスティックス、スポンサー公開データに関するご質問は、[sponsor@vuejs.org](mailto:sponsor@vuejs.org?subject=Vue.js%20sponsorship%20inquiry) までお問い合わせください。

## 企業として Vue を支援する {#sponsoring-vue-as-a-business}

Vue のスポンサーになると、Web サイトや GitHub プロジェクトの README を通じて、世界中の **200 万人**を超える Vue 開発者に大きく露出できます。これは直接的に見込み客を獲得するだけでなく、オープンソースを大切にする企業としてブランド認知度も向上させます。これは無形資産ですが、開発者向け製品を開発する企業にとっては、コンバージョン率の向上につながるため、非常に重要な資産です。

Vue を使用して収益を上げる製品を構築している場合、Vue の開発を後援することはビジネス上理にかなっています。**これにより、あなたの製品が依存しているプロジェクトが健全で活発に維持されることが保証されます。** また、Vue コミュニティーでの露出と肯定的なブランドイメージにより、Vue の開発者を引き付け、採用することが容易になります。

私たちの訪問者はすべて開発者であるため、ターゲット顧客が開発者である製品を作っている場合はスポンサーシップによる露出を通じて質の高いトラフィックを獲得できます。また、スポンサーシップはブランドの認知度を高め、コンバージョンを向上させます。

## 個人として Vue を支援する {#sponsoring-vue-as-an-individual}

もしあなたが個人ユーザーで、Vue を使用して生産性を楽しんでいるのであれば、感謝のしるしとして（たまにコーヒーをおごるような感じで）寄付を検討してみてください。私たちのチームメンバーの多くは、GitHub Sponsors を通じてスポンサーシップや寄付を受け付けています。[チームページ](/about/team)の各メンバーのプロフィールにある "Sponsor" ボタンを探してみてください。

また、企業として Vue のスポンサーになるよう雇用主を説得できます。これは簡単にはいかないでしょうが、企業によるスポンサーシップは通常、個人の寄付よりも OSS プロジェクトの持続可能性に大きな影響を与えるので、成功すれば私たちにとってはるかに大きな助けになります。

## ティアごとの特典 {#tier-benefits}

- **Global Special Sponsor**:
  - 全世界で **1 つ**のスポンサー限定。<span v-if="!data?.special">現在空いています。[お問い合わせください](mailto:sponsor@vuejs.org?subject=Vue.js%20special%20sponsor%20inquiry)！</span><span v-else>（現在満席）</span>
  - （独占）[vuejs.org](/) のトップページで、**スクロールしないで見える範囲**にロゴを掲載。
  - （独占）[Vue の公式 X アカウント](https://x.com/vuejs)（フォロワー 32 万人）を通じて、主要な製品発表時に特別な言及と定期的なリツイート。
  - すべての場所で、以下のティアよりも最も目立つロゴを掲載。
- **Platinum（USD$2,000/月）**:
  - [vuejs.org](/) のトップページに目立つロゴを掲載。
  - すべてのコンテンツページのサイドバーに目立つロゴを掲載。
  - [`vuejs/core`](https://github.com/vuejs/core) と [`vuejs/vue`](https://github.com/vuejs/vue) の README に目立つロゴを掲載。
- **Gold（USD$500/月）**:
  - [vuejs.org](/) のトップページに大きなロゴを掲載。
  - `vuejs/core` と `vuejs/vue` の README に大きなロゴを掲載。
- **Silver（USD$250/月）**:
  - `vuejs/core` と `vuejs/vue` の `BACKERS.md` ファイルに、中くらいのロゴを掲載。
- **Bronze（USD$100/月）**:
  - `vuejs/core` と `vuejs/vue` の `BACKERS.md` ファイルに、小さなロゴを掲載。
- **Generous Backer（USD$50/月）**:
  - `vuejs/core` と `vuejs/vue` の `BACKERS.md` ファイルに、名前を掲載（Individual Backer より上）。
- **Individual Backer（USD$5/月）**:
  - `vuejs/core` と `vuejs/vue` の `BACKERS.md` ファイルに、名前を掲載。

## 現在のスポンサー {#current-sponsors}

### Special Global Sponsor {#special-global-sponsor}

<SponsorsGroup tier="special" placement="page" />

### Platinum {#platinum}

<SponsorsGroup tier="platinum" placement="page" />

### Platinum（中国） {#platinum-china}

<SponsorsGroup tier="platinum_china" placement="page" />

### Gold {#gold}

<SponsorsGroup tier="gold" placement="page" />

### Silver {#silver}

<SponsorsGroup tier="silver" placement="page" />
