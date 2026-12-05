<template>
  <div class="page">
    <h1>MissRirica プライバシーポリシーと利用規約</h1>
    <p class="meta">運営: 果物リン（Riin Fruit）／ 改定日: 2026-12-05（バグ報告・要望のフォームを追加）</p>

    <h2>プライバシーポリシー</h2>
    <p>MissRirica（以下「本アプリ」）は、Misskey のサーバーに接続して使うクライアントアプリです。本アプリが扱う情報と、その使い道を説明します。</p>

    <h3>1. アカウントとログイン情報</h3>
    <p>本アプリは独自のアカウントを作りません。ログインに使うトークンやアカウントの情報は端末の中にだけ保存し、接続先の Misskey サーバーとの通信にだけ使います。開発者のサーバーには送りません。投稿・タイムラインなどの内容は、接続先の Misskey サーバーとだけやり取りします。</p>

    <h3>2. プッシュ通知（通知を有効にした場合）</h3>
    <p>通知を届けるため、次の情報を開発者が運用する通知の中継サーバー（Cloudflare Workers 上で動作）に保存します。</p>
    <ul>
      <li>端末の通知用トークン（Firebase Cloud Messaging の登録トークン）</li>
      <li>接続先の Misskey サーバーの URL と、通知の受信に使う暗号鍵</li>
      <li>通知の設定（受け取る通知の種類、通知の文面の形式、文面に使う自分の表示名とサーバー名）</li>
    </ul>
    <p>Misskey サーバーから届く通知の内容は、中継サーバーで復号して通知の文面に組み立て、Google（Firebase Cloud Messaging）と Apple（Apple Push Notification service）を通じて端末へ届けます。通知の内容は中継サーバーに保存しません。通知に画像を表示するため、リアクションの絵文字・添付画像・送り主のアイコンの URL を通知に含めることがあります。</p>
    <p>アカウントを削除するか通知をオフにすると、中継サーバーの登録を削除します。</p>

    <h3>3. エラー報告（オフにできます）</h3>
    <p>アプリの不具合を直すため、エラーの情報を Sentry（Functional Software, Inc.）へ送ります。既定はオンで、Riricaメニューの「エラー報告」でいつでもオフにできます（2026-12 の更新から既定をオンにしました）。</p>
    <ul>
      <li>送る情報: エラーの内容と発生箇所、端末の機種・OS・アプリの版、エラー直前の操作の記録（通信先の URL と画面の移動。URL のクエリは除く）、サーバーとアプリのバージョンが合わないときのサーバー名とそのバージョン</li>
      <li>送らない情報: 投稿の本文、アカウント、トークン、パスワード</li>
    </ul>
    <p>IP アドレスは保存しない設定にしていますが、Sentry が通信元からおおまかな地域を推定して記録することがあります。エラー報告をオフにすると、それ以降は送りません。</p>

    <h3>4. バグ報告・要望（送ったときだけ）</h3>
    <p>Riricaメニューの「バグ報告・要望」から送った内容を、Sentry（Functional Software, Inc.）で受け取ります。送るボタンを押したときだけ送り、エラー報告をオフにしていても送れます。</p>
    <ul>
        <li>送る情報: 選んだ種類（バグ・要望）、書いたタイトルと内容、返信先（書いた場合のみ。メールアドレスや Misskey のアカウントなど）、端末の機種・OS・アプリの版</li>
        <li>返信先は、問い合わせへの返事にだけ使います</li>
    </ul>

    <h3>5. 第三者のサービス</h3>
    <table>
      <tr><th>サービス</th><th>使い道</th></tr>
      <tr><td>接続先の Misskey サーバー</td><td>本アプリの主な機能。各サーバーの運営者のプライバシーポリシーが適用されます</td></tr>
      <tr><td><a href="https://firebase.google.com/support/privacy" target="_blank" rel="noopener noreferrer">Firebase Cloud Messaging（Google）</a></td><td>プッシュ通知の配送</td></tr>
      <tr><td><a href="https://www.apple.com/legal/privacy/" target="_blank" rel="noopener noreferrer">Apple Push Notification service（Apple）</a></td><td>iOS へのプッシュ通知の配送</td></tr>
      <tr><td><a href="https://www.cloudflare.com/privacypolicy/" target="_blank" rel="noopener noreferrer">Cloudflare Workers（Cloudflare）</a></td><td>通知の中継サーバーの運用</td></tr>
      <tr><td><a href="https://sentry.io/privacy/" target="_blank" rel="noopener noreferrer">Sentry（Functional Software）</a></td><td>エラー報告（オフにできます）、バグ報告・要望の受け付け</td></tr>
    </table>
    <p>本アプリは、広告の表示・利用者の追跡（トラッキング）を行いません。集めた情報を販売しません。</p>

    <h2>利用規約</h2>
    <p>本アプリを利用することにより、この利用規約に同意したものとみなします。</p>
    <h3>有害なコンテンツについて</h3>
    <p>本アプリを使って、倫理的に問題のある、法律に違反する、その他品位に反するコンテンツを投稿することを禁止します。人種差別的・性的・暴力的・脅迫的・嫌がらせ的な表現、プライバシーや著作権を侵害する内容などが含まれます。不適切なコンテンツやユーザーは、各サーバーの通報・ミュート・ブロックの機能で報告・非表示にできます。</p>
    <h3>不当な使用について</h3>
    <p>不正な手段でのアクセス、他人のアカウントの不正な使用、サービスの改ざん・妨害・悪用などを禁止します。</p>
    <h3>その他</h3>
    <p>本アプリの内容は予告なく変更し、提供を停止することがあります。本アプリの利用により生じた損害について、開発者は責任を負いません。このポリシーは必要に応じて改定し、改定後の内容は本アプリと本ページに掲載します。</p>

    <h2 id="contact">問い合わせ</h2>
    <p>nassii74@gmail.com</p>
  </div>
</template>

<style scoped>
.meta {
  opacity: 0.7;
  font-size: 0.9em;
}
table {
  border-collapse: collapse;
}
th,
td {
  border: 1px solid rgba(127, 127, 127, 0.4);
  padding: 4px 8px;
  text-align: left;
  vertical-align: top;
}
</style>
