---
layout: default
nav_title: スロットル清掃をやってみた
title: ソリオのスロットルバルブ清掃をDIYで実施｜発進時のもたつきとアイドリング改善
description: ソリオで発進時のもたつきやアクセルレスポンス低下を感じ、スロットルバルブ清掃をDIYで実施しました。使用した道具、注意点、清掃手順、清掃前後の変化を写真付きでまとめています。
date: 2026-01-13
category: solio
series: fuel-economy-verification
tags:
  - diy
  - try-and-error
  - solio
  - maintenance
  - engine-dirt
---

<div class="container my-4">

  <!-- 導入 -->
  <div class="alert alert-warning">
    信号待ちからの発進でもたつく、  
    アクセルを少し踏んだときの反応が鈍い。  
    <br>
    そんな症状をきっかけに、スロットルバルブ清掃を行いました。
  </div>

  <p>
    今回は、私のソリオで実際に行った  
    <strong>スロットルバルブ清掃の手順と、清掃前後の変化</strong>を  
    実体験ベースでまとめています。
  </p>

  <hr>

  <!-- 清掃前に感じたこと -->
  <div class="card my-4">
    <div class="card-body">
      <h4 class="fw-bold mb-3">スロットルバルブ清掃前に感じたこと</h4>
      <ul class="mb-0">
        <li>信号待ちからの発進時、かなり踏み込まないと前の車に追いつけない</li>
        <li>アクセルを少しだけ踏んだときのエンジンの応答が遅い</li>
        <li>スロットルバルブ清掃で燃費が改善するかもしれないという期待</li>
      </ul>
    </div>
  </div>

  <!-- 用意した道具 -->
  <div class="card my-4">
    <div class="card-body">
      <h4 class="fw-bold mb-3">用意した道具</h4>

      <div class="row">
        <div class="col-md-6 mb-3">
          <img src="{{ site.baseurl }}/assets/img/throttle/tools.jpg"
               class="img-fluid rounded border"
               alt="スロットルバルブ清掃に使用した道具一式">
        </div>
        <div class="col-md-6">
          <ul>
            <li>ストレート社 スロットルバルブクリーナー</li>
            <li>小さめのモンキーレンチ</li>
            <li>落下防止ストラップ</li>
            <li>マイクロファイバータオル（ダイソー）</li>
            <li>背抜きゴム手袋（ダイソー）</li>
            <li>つっかえ棒</li>
            <li>ミニクッション</li>
          </ul>
        </div>
      </div>
    </div>
  </div>

  <!-- 注意点 -->
  <div class="alert alert-danger my-4">
    <h4 class="fw-bold mb-3">スロットルバルブ清掃の注意点</h4>
    <ul class="mb-0">
      <li>
        電子スロットル車では、クリーナー液が内部に垂れないよう注意  
        （電子スロットル故障の原因になります）
      </li>
      <li>
        スロットルバタフライは<strong>力を加えて動かさない</strong>  
        （電子制御のため故障します）
      </li>
      <li>
        清掃はスロットルバタフライ周辺のみ  
        奥まで清掃してもメリットはなく、リスクが増えます
      </li>
      <li>
        PCVホースを外す場合、バンド形状によっては工具が追加で必要
      </li>
      <li>
        PCVホースを外さずに曲げる場合、劣化していると割れる可能性あり
      </li>
    </ul>
  </div>

  <!-- 手順 -->
  <div class="card my-4">
    <div class="card-body">
      <h4 class="fw-bold mb-3">スロットルバルブ清掃手順</h4>
      <div class="row">
        <div class="col-md-6 mb-3">
          <p>清掃で分解する部分</p>
          <img src="{{ site.baseurl }}/assets/img/throttle/cleaning0.jpg"
               class="img-fluid rounded border mb-3"
              alt="清掃で分解する部分">
        </div>
      <div class="col-md-6">
        <ol>
          <li>モンキーレンチに落下防止ストラップを付け、手首に通す</li>
          <li>背抜きゴム手袋を装着</li>
          <li>エアクリーナーボックス出口側の吸気ホースのバンドを緩める</li>
          <li>スロットルボディ上部の吸気ホースのバンドを緩める</li>
          <li>PCVホースは柔らかかったため外さずに対応</li>
          <li>ホースを外し、スロットルバルブを露出させる</li>
          <li>ブレーキを踏まずにスタートボタンを押し、ACCをON</li>
          <li>
            つっかえ棒とミニクッションで  
            アクセルペダルを全開状態に固定
          </li>
          <li>スロットルバタフライが全開になっていることを確認</li>
          <li>繊細な作業のため、ここから手袋を外す</li>
          <li>
            マイクロファイバータオルの角に  
            クリーナーをしみ込ませる（垂れない量）
          </li>
          <li>
            内壁をやさしく拭く  
            （バタフライに力がかからないよう注意）
          </li>
          <li>
            汚れが付かなくなるまで、  
            角を変えながら拭き取りを繰り返す
          </li>
          <li>
            より細心の注意を払いながら  
            スロットルバタフライもやさしく清掃
          </li>
          <li>汚れが付かなくなったら終了</li>
          <li>アクセル固定を解除し、全閉に戻ることを確認</li>
          <li>ホースを元に戻し、バンドを締める</li>
          <li>エンジン始動</li>
          <li>
            暖気後は700rpmで安定 →  
            5分後に規定の650rpmまで低下
          </li>
        </ol>
      </div>

      <img src="{{ site.baseurl }}/assets/img/throttle/cleaning1.jpg"
           class="img-fluid rounded border mb-3"
           alt="スロットルバルブ清掃">
      <img src="{{ site.baseurl }}/assets/img/throttle/cleaning2.jpg"
           class="img-fluid rounded border mb-3"
           alt="スロットルバルブの汚れ">
    </div>
  </div>

  <!-- 清掃後 -->
  <div class="card my-4 border-success">
    <div class="card-body">
      <h4 class="fw-bold mb-3">スロットルバルブ清掃後に感じたこと</h4>
      <ul class="mb-0">
        <li>発進時のトルク感が増し、力強く加速するようになった</li>
        <li>アクセルを少し踏んだときのエンジン応答が明らかに改善</li>
        <li>燃費については今後継続して確認予定</li>
        <li>
          思ったより簡単だったため、  
          今後は1年に1回程度DIYで清掃予定
        </li>
      </ul>
    </div>
  </div>

  <!-- アフィリエイト -->
  <div class="card my-4">
    <div class="card-body">
      <h4 class="fw-bold mb-3">今回使用したスロットルバルブクリーナー</h4>
      <p>
        ストレート社のスロットルバルブクリーナーを使用しました。  
        コスパが良く、スロットル内部のコーティングを傷めにくいため、  
        ウエスにしみ込ませて拭き取る方法なら安心して使えます。
      </p>
      <a href="https://www.amazon.co.jp/STRAIGHT-%E3%82%B9%E3%83%88%E3%83%AC%E3%83%BC%E3%83%88-%E3%82%B9%E3%83%AD%E3%83%83%E3%83%88%E3%83%AB%E3%83%90%E3%83%AB%E3%83%96%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%8A%E3%83%BC-180ml-36-064/dp/B0DZNV9S34?crid=I05J7433R201&dib=eyJ2IjoiMSJ9.OIgSPbl4B8KGP_Ec3jQMxlmMCvi8FyZT1VvSKAMe0YvaiU1To0d6VdAxFE9Axs-nbbwMPsipGRLqx3UqNwYoqNBjaJR0OQqq8ZcesusUYDG4k8FWBeeHSoRa11zTRdAdV5fvtsuPO1No2osst3JdvqOS3g8SUEDTXryzjZnRJZRn02AX60snxnqPRq4P9vESX8Nc6ys_XBwHtJ8yTtIzHmCquo0QG6gWJ_KOVhOCUJw78NnXZ9Br4ZHR_cIgsPtqPtYc3DNsqj33HCFTa0XI6Of5WnlwMbqXu1VcgE7QjoA.sZPOwFZ1xiDhw869wmHD1Cj-daaLLOVD9OhoN628V8g&dib_tag=se&keywords=%E3%82%B9%E3%83%AD%E3%83%83%E3%83%88%E3%83%AB%E3%83%90%E3%83%AB%E3%83%96%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%8A%E3%83%BC&qid=1768363251&sprefix=%E3%82%B9%E3%83%AD%E3%83%83%E3%83%88%E3%83%AB%E3%83%90%E3%83%AB%E3%83%96%2Caps%2C196&sr=8-2&linkCode=ll2&tag=funyapar0d-22&linkId=f120591337fb77480a1e834eebe14040&ref_=as_li_ss_tl"
         class="btn btn-outline-primary"
         target="_blank" rel="nofollow">
        商品ページを見る
      </a>
    </div>
  </div>

  <!-- 関連ページ -->
  <div class="row my-4">
    <div class="col-md-6 mb-3">
      <div class="card h-100 shadow-sm">
        <div class="card-body">
          <h5 class="fw-bold">アイドリング回転数が下がらない原因</h5>
          <p>
            アイドリングが高止まりする原因と、  
            実際に改善した事例をまとめています。
          </p>
          <a href="{{ site.baseurl }}/knowledge/idle-high/"
             class="btn btn-outline-secondary">
            ページを見る
          </a>
        </div>
      </div>
    </div>

    <div class="col-md-6 mb-3">
      <div class="card h-100 shadow-sm border-warning">
        <div class="card-body">
          <h5 class="fw-bold">FCR-062 を使ってみた</h5>
          <p>
            燃料添加剤FCR-062を使用した実体験レビューです。
          </p>
          <a href="{{ site.baseurl }}/solio/diy/fuel/fcr062-effect/"
             class="btn btn-warning fw-bold">
            レビューを見る
          </a>
        </div>
      </div>
    </div>
  </div>

</div>
