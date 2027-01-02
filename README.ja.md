# Awesome Trading Stock（日本語）

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English README](README.md)

**株式／マーケット／トレーディング**向けの有用なリソースの厳選リストです。マーケットデータ API、チャート、バックテスト、ブローカー資料、開示情報、クオンツツール、そして日本（JPX／EDINET／J-Quants）を中心にまとめています。できるだけ公式／プロジェクトの耐久性のある URL を優先しています。 バッジは GitHub の統計(⭐ スター数・最新リリース日 YYYY/MM/DD・最終コミット)を示し、[shvyac/b](https://github.com/shvyac/b) が毎日更新します。

**発見・学習用のリストです。** 投資助言・売買推奨ではなく、ブローカーや戦略のランキングでもありません。

## 目次

- [マーケットデータ・API](#マーケットデータapi)
- [チャート・ターミナル](#チャートターミナル)
- [バックテスト・リサーチ](#バックテストリサーチ)
- [ブローカー・執行 API](#ブローカー執行-api)
- [テクニカル分析](#テクニカル分析)
- [クオンツ／ML プラットフォーム](#クオンツml-プラットフォーム)
- [開示・ファンダメンタルズ](#開示ファンダメンタルズ)
- [日本市場](#日本市場)
- [学習・論文](#学習論文)
- [関連リスト](#関連リスト)
- [コントリビューション](#コントリビューション)
- [shvyac の awesome リスト](#shvyac-の-awesome-リスト)

---

## マーケットデータ・API

リサーチやアプリ向けのヒストリカル／ストリーミング市場データ。

- [OpenBB（英語）](https://openbb.co/) ![](https://shvyac.github.io/b/openbq-org/OpenBB.svg) - アナリスト・クオンツ・AI エージェント向けのオープンデータ基盤。運営会社は2026年8月に事業を終了し全製品をオープンソース化、現在は非営利団体 [OpenBQ](https://openbq.org/) がプロジェクトを継承（[告知](https://openbb.co/blog/openbb-belongs-to-everyone)）。GitHub リポジトリは openbq-org 組織へ移管。（[GitHub](https://github.com/openbq-org/OpenBB)）
- [yfinance（英語）](https://ranaroussi.github.io/yfinance/) ![](https://shvyac.github.io/b/ranaroussi/yfinance.svg) - Yahoo Finance 系マーケットデータへの Python アクセス（コミュニティ維持）。（[GitHub](https://github.com/ranaroussi/yfinance)）
- [PhotonData](https://github.com/photon-research/photondata) ![](https://shvyac.github.io/b/photon-research/photondata.svg) - 株式・ETF・先物の履歴データをローカルの Parquet ファイルに保存し、DuckDB で検索できる。一部のデータ提供元では認証情報が必要。
- [Massive（旧 Polygon.io）（英語）](https://massive.com/) - 株式・オプション・指数・FX・先物の REST／WebSocket マーケットデータ（Polygon.io から改称。旧ドメインはリダイレクト）。（[MCP サーバー](https://github.com/massive-com/mcp_massive) ![](https://shvyac.github.io/b/massive-com/mcp_massive.svg)）
- [GEX Levels API（英語）](https://gex-levels.com/api/docs) - オプションのポジショニングや、NQ・ES向けに換算した価格水準を取得できる個人利用向けの有料REST API。サンプルには合成データを使用。
- [Databento（英語）](https://databento.com/) ![](https://shvyac.github.io/b/databento/databento-python.svg) - 取引所フィード直結の従量課金型ヒストリカル／リアルタイム市場データ（米国株・オプション・先物）。ティック・板情報レベルまで取得可能。（[Python クライアント](https://github.com/databento/databento-python)）
- [tickstream（英語）](https://tick-stream.xyz/docs) - CME・CBOT・NYMEX・COMEX 先物のティックと板情報、米国オプションチェーンを取得できる REST／WebSocket API。API キーが必要で、15 分遅延の無料プランあり。（[Python クライアント](https://github.com/Alx90s/tickstream-python)、[MCP サーバー](https://github.com/Alx90s/tickstream-mcp)）
- [Tiingo（英語）](https://www.tiingo.com/) - 終値および IEX 系株式データ API。
- [Alpha Vantage（英語）](https://www.alphavantage.co/) - 株式・FX・暗号資産 API（無料開発者枠あり）。
- [Nasdaq Data Link（Quandl）（英語）](https://data.nasdaq.com/) - 経済・オルタナティブデータセットのマーケットプレイス。
- [AKShare（英語／中国語）](https://akshare.akfamily.xyz/) ![](https://shvyac.github.io/b/akfamily/akshare.svg) - 中国市場に強い Python 金融データインタフェース。（[GitHub](https://github.com/akfamily/akshare)）
- [ccxt（英語）](https://github.com/ccxt/ccxt) ![](https://shvyac.github.io/b/ccxt/ccxt.svg) - 100以上の暗号資産取引所と予測市場を横断する統一取引／マーケットデータ API（JS／TS、Python、C#、PHP、Go、Java、Rust）。
- [SiftingIO（英語）](https://sifting.io/docs) - 米国株式・ETF、FX、コモディティ、暗号資産のリアルタイム REST／WebSocket データと REST 経由のヒストリカルデータ。アカウントと API キーが必要で、評価・社内の非商用利用向けに上限付き無料プランがあります。
- [CryptoRill（英語）](https://cryptorill.com) - 暗号資産のマーケットデータ API（REST／WebSocket）と、フレームワーク非依存の UI コンポーネント。個人・非営利・年間売上 $1M 未満の企業は API キー不要の無料枠あり。

---

## チャート・ターミナル

可視化とインタラクティブ分析。

- [TradingView（英語）](https://www.tradingview.com/) - チャート、スクリーナー、アイデア共有。カスタム指標は Pine Script。
- [Pine Script v6 リファレンス（英語）](https://www.tradingview.com/pine-script-reference/v6/) - 公式 Pine 言語リファレンス。
- [Lightweight Charts（英語）](https://www.tradingview.com/lightweight-charts/) ![](https://shvyac.github.io/b/tradingview/lightweight-charts.svg) - TradingView のオープンソース HTML5 金融チャート。（[GitHub](https://github.com/tradingview/lightweight-charts)）
- [Fincept Terminal（英語）](https://github.com/Fincept-Corporation/FinceptTerminal) ![](https://shvyac.github.io/b/Fincept-Corporation/FinceptTerminal.svg) - 市場分析・投資リサーチ・経済データ向けのオープンソースのファイナンスターミナル（C++／Qt）。
- [Pairlens（英語）](https://pairlens.finance/) ![](https://shvyac.github.io/b/Pairlens/trading-terminal.svg) - カスタマイズ可能なチャート、Python インジケーター、模擬取引を備えた、無料のソースアベイラブル（source-available）ターミナル。（[GitHub](https://github.com/Pairlens/trading-terminal)）
- [mplfinance（英語）](https://github.com/matplotlib/mplfinance) ![](https://shvyac.github.io/b/matplotlib/mplfinance.svg) - pandas 向け Matplotlib ローソク足／OHLC 描画（2024年8月以降コミットなし）。
- [TraderSight（英語）](https://www.tradersight.com/) - 米国株式とETFの日次終値ベースのスクリーナー。スイングトレードの候補と日足チャートを確認できる。
- [Sidechair Trading（英語）](https://sidechair.trading/) ![](https://shvyac.github.io/b/new.svg) - 149 市場に対応したブラウザチャート。Pine Script v5・v6 のスクリプトの大半がそのまま動き、バックテスト、バーリプレイ、フットプリントに対応。フリーミアム。

---

## バックテスト・リサーチ

戦略研究向けのイベント駆動／ベクトル化エンジン（まず紙上／シミュレーション）。

- [QuantConnect Lean（英語）](https://www.lean.io/) ![](https://shvyac.github.io/b/QuantConnect/Lean.svg) - オープンソースのアルゴ取引エンジン（Python／C#）。クラウドとローカル両対応。（[GitHub](https://github.com/QuantConnect/Lean)）
- [NautilusTrader（英語）](https://nautilustrader.io/) ![](https://shvyac.github.io/b/nautechsystems/nautilus_trader.svg) - 高性能イベント駆動トレーディング基盤（Rust コア、Python）。（[GitHub](https://github.com/nautechsystems/nautilus_trader)）
- [backtrader（英語）](https://www.backtrader.com/) ![](https://shvyac.github.io/b/mementum/backtrader.svg) - 定番の Python バックテストライブラリ（成熟済みで近年の開発は少なめ）。（[GitHub](https://github.com/mementum/backtrader)）
- [vectorbt（英語）](https://vectorbt.dev/) ![](https://shvyac.github.io/b/polakowo/vectorbt.svg) - 高速なベクトル化バックテストとポートフォリオ分析。（[GitHub](https://github.com/polakowo/vectorbt)）
- [backtesting.py（英語）](https://kernc.github.io/backtesting.py/) ![](https://shvyac.github.io/b/kernc/backtesting.py.svg) - 軽量な Python バックテスター。（[GitHub](https://github.com/kernc/backtesting.py)）
- [OpenBacktesting（英語）](https://docs.openbacktesting.com/) ![](https://shvyac.github.io/b/lucidcog/openbacktesting.svg) - pandas 統計とパラメータ最適化に対応した、単一資産向け Python 履歴バックテストフレームワーク。（[GitHub](https://github.com/lucidcog/openbacktesting)）
- [Zipline Reloaded（英語）](https://github.com/stefan-jansen/zipline-reloaded) ![](https://shvyac.github.io/b/stefan-jansen/zipline-reloaded.svg) - Quantopian Zipline のメンテ継続フォーク。
- [hftbacktest（英語）](https://github.com/nkaz001/hftbacktest) ![](https://shvyac.github.io/b/nkaz001/hftbacktest.svg) - 板の待ち行列位置・レイテンシ・L2/L3 板を考慮する高頻度／マーケットメイク向けバックテスター（Rust、Python）。
- [StockSharp（英語）](https://stocksharp.com/) ![](https://shvyac.github.io/b/StockSharp/StockSharp.svg) - 株式・FX・暗号・オプション向けフル取引プラットフォーム（C#）。（[GitHub](https://github.com/StockSharp/StockSharp)）
- [Jesse（英語）](https://jesse.trade/) ![](https://shvyac.github.io/b/jesse-ai/jesse.svg) - 暗号資産向け Python 取引／バックテストフレームワーク。（[GitHub](https://github.com/jesse-ai/jesse)）
- [freqtrade（英語）](https://www.freqtrade.io/) ![](https://shvyac.github.io/b/freqtrade/freqtrade.svg) - バックテストとハイパーパラメータ探索付きのオープンソース暗号取引ボット。（[GitHub](https://github.com/freqtrade/freqtrade)）
- [Hummingbot（英語）](https://hummingbot.org/) ![](https://shvyac.github.io/b/hummingbot/hummingbot.svg) - CEX／DEX コネクタ経由で暗号資産のマーケットメイク・裁定ボットを構築・運用するオープンソースフレームワーク。（[GitHub](https://github.com/hummingbot/hummingbot)）
- [Lumibot（英語）](https://github.com/Lumiwealth/lumibot) ![](https://shvyac.github.io/b/Lumiwealth/lumibot.svg) - バックテスト・ペーパー・実運用を複数ブローカー（株式・オプション・先物・FX・暗号資産）で扱える Python トレーディングフレームワーク。LLM エージェント連携あり。
- [bt（英語）](https://pmorissette.github.io/bt/) ![](https://shvyac.github.io/b/pmorissette/bt.svg) - 再利用可能な algo をツリー構造で組み合わせて戦略を構成する柔軟な Python バックテストフレームワーク。（[GitHub](https://github.com/pmorissette/bt)）
- [PyBroker（英語）](https://www.pybroker.com/) ![](https://shvyac.github.io/b/edtechre/pybroker.svg) - 機械学習戦略に重点を置いた Python アルゴリズム取引フレームワーク。NumPy／Numba による高速バックテストエンジンとウォークフォワード分析を備える。（[GitHub](https://github.com/edtechre/pybroker)）
- [PhotonTest](https://github.com/photon-research/photontest) ![](https://shvyac.github.io/b/photon-research/photontest.svg) - 複数の戦略を同じ口座でバックテストし、資金・取引コスト・ポジション制限をまとめて扱う。Python と RealTest 形式に近いスクリプトに対応。

---

## ブローカー・執行 API

公式または広く使われるブローカー／ゲートウェイ資料（各国の規制と口座適格性を確認してください）。

- [Alpaca Docs（英語）](https://docs.alpaca.markets/) - 株式／オプション／暗号の API。ペーパートレードあり。ドキュメントは地域別（US、EU、UK、JP など）に分割。（[alpaca-py](https://github.com/alpacahq/alpaca-py) ![](https://shvyac.github.io/b/alpacahq/alpaca-py.svg)、[公式 MCP サーバー](https://github.com/alpacahq/alpaca-mcp-server) ![](https://shvyac.github.io/b/alpacahq/alpaca-mcp-server.svg)）
- [Interactive Brokers — TWS API（英語）](https://www.interactivebrokers.com/campus/ibkr-api-page/twsapi-doc/) - TWS／IB Gateway 経由のマルチアセット API（最近のバージョンは Protobuf メッセージング、Python 3.11 以上）。
- [ib_async（英語）](https://github.com/ib-api-reloaded/ib_async) ![](https://shvyac.github.io/b/ib-api-reloaded/ib_async.svg) - ib_insync のコミュニティ後継。IB TWS API 向けの扱いやすい Python（asyncio）ラッパー。（元の [ib_insync](https://github.com/erdewit/ib_insync) ![](https://shvyac.github.io/b/erdewit/ib_insync.svg) リポジトリはアーカイブ済み）
- [Tradier API（英語）](https://docs.tradier.com/) - 米国株・オプション向けのブローカー REST／ストリーミング API（documentation.tradier.com から移転）。
- [schwab-py（英語）](https://schwab-py.readthedocs.io/) ![](https://shvyac.github.io/b/alexgolec/schwab-py.svg) - Charles Schwab Trader API の非公式 Python ラッパー（旧 TD Ameritrade API 利用者の移行先）。OAuth・クォート・ストリーミング・発注に対応。（[GitHub](https://github.com/alexgolec/schwab-py)）
- [kabuステーション API](https://kabucom.github.io/kabusapi/ptal/) ![](https://shvyac.github.io/b/kabucom/kabusapi.svg) - 国内株式／派生商品向け API（三菱UFJ eスマート証券）。（[GitHub](https://github.com/kabucom/kabusapi)）

---

## テクニカル分析

指標・シグナル用ヘルパー。

- [TA-Lib（英語）](https://ta-lib.org/) - 広く使われるテクニカル分析 C ライブラリ（Python バインディングあり）。（[Python ラッパー](https://github.com/TA-Lib/ta-lib-python) ![](https://shvyac.github.io/b/TA-Lib/ta-lib-python.svg)）
- [pandas-ta（英語）](https://pypi.org/project/pandas-ta/) - pandas DataFrame 拡張としてのテクニカル指標（元の GitHub リポジトリと pandas-ta.dev サイトは閲覧不可。PyPI の最新は 2025年9月の 0.4.71b0 ベータ、Python 3.12 以上）。
- [ta（英語）](https://github.com/bukosabino/ta) ![](https://shvyac.github.io/b/bukosabino/ta.svg) - pandas／NumPy ベースのテクニカル指標。
- [Kand（英語）](https://github.com/kand-ta/kand) ![](https://shvyac.github.io/b/kand-ta/kand.svg) - 高速テクニカル分析（Rust／Python／WASM）。
- [talipp（英語）](https://github.com/nardew/talipp) ![](https://shvyac.github.io/b/nardew/talipp.svg) - Python 向けインクリメンタル型テクニカル分析ライブラリ。新しい足の到着ごとに指標を O(1) で更新でき、ストリーミング／実運用向き。

---

## クオンツ／ML プラットフォーム

ファクターモデル、ML ワークフロー、ポートフォリオ分析向けリサーチスタック。

- [Microsoft Qlib（英語）](https://qlib.readthedocs.io/) ![](https://shvyac.github.io/b/microsoft/qlib.svg) - AI 志向の定量投資プラットフォーム。（[GitHub](https://github.com/microsoft/qlib)）
- [gs-quant（英語）](https://developer.gs.com/docs/gsquant/) ![](https://shvyac.github.io/b/goldmansachs/gs-quant.svg) - Goldman Sachs の定量ツールキット（Python）。（[GitHub](https://github.com/goldmansachs/gs-quant)）
- [QuantStats（英語）](https://github.com/ranaroussi/quantstats) ![](https://shvyac.github.io/b/ranaroussi/quantstats.svg) - ポートフォリオ実績分析と tear sheet。
- [skfolio（英語）](https://skfolio.org/) ![](https://shvyac.github.io/b/skfolio/skfolio.svg) - scikit-learn 上に構築されたポートフォリオ最適化・リスク管理ライブラリ。（[GitHub](https://github.com/skfolio/skfolio)）
- [Riskfolio-Lib（英語）](https://riskfolio-lib.readthedocs.io/) ![](https://shvyac.github.io/b/dcajasn/Riskfolio-Lib.svg) - ポートフォリオ最適化ライブラリ（平均リスク、リスクパリティ、CVaR、ドローダウンモデル等）。（[GitHub](https://github.com/dcajasn/Riskfolio-Lib)）
- [QuantLib（英語）](https://www.quantlib.org/) ![](https://shvyac.github.io/b/lballabio/QuantLib.svg) - デリバティブ価格評価・債券・リスクモデリング向けのフリー／オープンソース C++ ライブラリ（Python バインディングあり）。（[GitHub](https://github.com/lballabio/QuantLib)）
- [FinGPT（英語）](https://github.com/AI4Finance-Foundation/FinGPT) ![](https://shvyac.github.io/b/AI4Finance-Foundation/FinGPT.svg) - オープンソースの金融 LLM リソース（AI4Finance）。
- [FinRobot（英語）](https://github.com/AI4Finance-Foundation/FinRobot) ![](https://shvyac.github.io/b/AI4Finance-Foundation/FinRobot.svg) - 金融アプリ向けオープンソース AI エージェント基盤。
- [FinRL（英語）](https://github.com/AI4Finance-Foundation/FinRL) ![](https://shvyac.github.io/b/AI4Finance-Foundation/FinRL.svg) - 定量ファイナンス向けの深層強化学習フレームワーク（学習／検証／取引パイプライン、市場環境）。AI4Finance 製。
- [TradingAgents（英語）](https://github.com/TauricResearch/TradingAgents) ![](https://shvyac.github.io/b/TauricResearch/TradingAgents.svg) - マルチエージェント LLM トレーディング研究フレームワーク。
- [Kronos（英語）](https://github.com/shiyu-coder/Kronos) ![](https://shvyac.github.io/b/shiyu-coder/Kronos.svg) - 金融の K 線（ローソク足）系列で事前学習したオープンソースの基盤モデル。価格・ボラティリティ予測や合成データ生成に利用できる。
- [RD-Agent（英語）](https://rdagent.readthedocs.io/) ![](https://shvyac.github.io/b/microsoft/RD-Agent.svg) - データ駆動型 R&D を自動化する Microsoft の LLM エージェントフレームワーク。Qlib 上でのクオンツ・ファクター／モデル探索（RD-Agent(Q)）を含む。（[GitHub](https://github.com/microsoft/RD-Agent)）
- [AI Hedge Fund（英語）](https://github.com/virattt/ai-hedge-fund) ![](https://shvyac.github.io/b/virattt/ai-hedge-fund.svg) - 教育目的のマルチエージェント LLM ヘッジファンド・シミュレーション。著名投資家ペルソナ・バリュエーション・センチメント・リスク管理の各エージェントが売買シグナルを出し、バックテスターで検証（実取引は行わない）。
- [Vibe-Trading（英語）](https://github.com/HKUDS/Vibe-Trading) ![](https://shvyac.github.io/b/HKUDS/Vibe-Trading.svg) - オープンソースの個人向け LLM トレーディングエージェント（香港大学 Data Intelligence Lab）。自然言語での戦略リサーチ、バックテスト、MCP 連携。
- [claude-trading-skills（英語）](https://github.com/tradermonty/claude-trading-skills) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/tradermonty/claude-trading-skills.svg) - 株式投資家・トレーダー向けの Claude Code スキル集。市場分析、テクニカルチャート、経済指標カレンダー、スクリーナー、戦略開発に対応（MIT。教育目的で、投資助言ではありません）。
- [daily_stock_analysis（中国語／英語）](https://github.com/ZhuLinsen/daily_stock_analysis) ![](https://shvyac.github.io/b/ZhuLinsen/daily_stock_analysis.svg) - LLM 駆動のマルチマーケット株式分析システム（中国 A 株中心）。複数ソースの相場・リアルタイムニュース・意思決定ダッシュボード・自動通知、無料の定期実行に対応。
- [TradeMaster（英語）](https://github.com/TradeMaster-NTU/TradeMaster) ![](https://shvyac.github.io/b/TradeMaster-NTU/TradeMaster.svg) - 強化学習志向の定量取引プラットフォーム（NTU）。
- [QuantDinger](https://github.com/OpenByteInc/QuantDinger) ![](https://shvyac.github.io/b/OpenByteInc/QuantDinger.svg) - AI を活用した市場調査、Python 戦略のバックテスト、ペーパートレードに対応するセルフホスト型のプラットフォーム。([GitHub](https://github.com/OpenByteInc/QuantDinger))
- [ArcticDB（英語）](https://github.com/man-group/ArcticDB) ![](https://shvyac.github.io/b/man-group/ArcticDB.svg) - Man Group 製のサーバーレス DataFrame データベース。時系列データを S3 や LMDB にバージョン付きで保存できる。ソース公開（BSL 1.1）で、本番・業務利用には有償ライセンスが必要。
- [csp（英語）](https://github.com/Point72/csp) ![](https://shvyac.github.io/b/Point72/csp.svg) - Point72 製のリアクティブなストリーム処理ライブラリ（C++ エンジン、Python API）。同じイベント駆動コードをシミュレーションとリアルタイムの両方で動かせる。

---

## 開示・ファンダメンタルズ

規制開示ポータルと構造化ファンダメンタルズ。

- [SEC EDGAR — Search Filings（英語）](https://www.sec.gov/search-filings) - 米国企業の開示検索（[全文検索](https://www.sec.gov/edgar/search/)）。
- [SEC EDGAR APIs（英語）](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) - 提出履歴・XBRL JSON の公式 API（`data.sec.gov`）。
- [FinanceToolkit（英語）](https://github.com/JerBouma/FinanceToolkit) ![](https://shvyac.github.io/b/JerBouma/FinanceToolkit.svg) - 財務諸表分析・財務比率・バリュエーション・リスク／パフォーマンス指標を透明に計算する Python ツールキット（MCP サーバーあり）。
- [EdgarTools（英語）](https://github.com/dgunning/edgartools) ![](https://shvyac.github.io/b/dgunning/edgartools.svg) - SEC EDGAR 提出書類（10-K／10-Q／8-K、XBRL 財務データ、Form 4、13F など）を読み込み・分析する Python ライブラリ（MIT）。
- [Earnings Call Transcript Scraper (Apify)（英語）](https://apify.com/johnvc/earnings-call-transcript-api) ![](https://shvyac.github.io/b/new.svg) - 話者別の決算説明会の書き起こしと、解析済みのSEC 8-K提出書類をJSONで返すAPI／MCPツール（レコード単位の従量課金）。
- [Chief Index（英語）](https://chiefindex.com) ![](https://shvyac.github.io/b/amosWeiskopf/chiefindex-ceo-benchmarks.svg) - 9,097社の上場企業について、Form 8-KのCEO交代、Form 4のインサイダー取引、13Fの著名投資家の保有状況を収録したオープンなSEC EDGARデータベース。[CC BY 4.0のCEOベンチマークCSV](https://github.com/amosWeiskopf/chiefindex-ceo-benchmarks)も提供。
- [DisconfirmAI（英語）](https://disconfirmai.com/en) - 投資仮説を立てる前に、開示書類や一次資料から反証を探すAI投資調査・読解プラットフォーム。Reading、Research、Radar、バリュエーションツールを提供。
- [EDINET](https://disclosure2.edinet-fsa.go.jp/) - 金融庁の電子開示システム（有価証券報告書など）。
- [EDINET API 操作ガイド等](https://disclosure2dl.edinet-fsa.go.jp/guide/static/disclosure/WEEK0060.html) - 公式 API／タクソノミ文書。
- [FRED（英語）](https://fred.stlouisfed.org/) - 米連邦準備の経済データ（マクロ時系列＋API）。

---

## 日本市場

取引所、公式データ、国内向けツール。

- [日本取引所グループ（JPX）](https://www.jpx.co.jp/) - 東証／大証などを含む取引所グループ（[English](https://www.jpx.co.jp/english/)）。
- [JPX マーケット情報・統計（英語）](https://www.jpx.co.jp/english/markets/index.html) - 公式の市場サマリーと統計。
- [J-Quants API](https://jpx-jquants.com/) - 個人向けのヒストリカル株価・財務など。V2 API（2025年12月）で API キー認証（V1 のトークン認証は廃止、2025年12月22日以降の登録者は V2 のみ）・公式 MCP サーバーに対応。2026年1月に CSV 一括提供と株式の分足・Tick データを追加（ライトプラン以上）。（[JPX 概要](https://www.jpx.co.jp/markets/other-data-services/j-quants-api/index.html)、[V1→V2 移行](https://jpx-jquants.com/ja/spec/migration-v1-v2)、[Python クライアント](https://github.com/J-Quants/jquants-api-client-python) ![](https://shvyac.github.io/b/J-Quants/jquants-api-client-python.svg)）
- [TDnet](https://www.release.tdnet.info/) - 適時開示情報伝達システム。
- [金融庁](https://www.fsa.go.jp/) - 政策・開示関連情報。
- [kabuステーション API](https://kabucom.github.io/kabusapi/ptal/) - 国内市場向け PC ベース取引 API。
- [python-kabusapi（英語）](https://github.com/shirasublue/python-kabusapi) ![](https://shvyac.github.io/b/shirasublue/python-kabusapi.svg) - kabuステーション API のコミュニティ Python バインディング（2021年以降更新なし）。

---

## 学習・論文

学習教材と論文コレクション（これも助言ではありません）。

- [Machine Learning for Trading（英語）](https://github.com/stefan-jansen/machine-learning-for-trading) ![](https://shvyac.github.io/b/stefan-jansen/machine-learning-for-trading.svg) - Jansen 著 ML for Trading のコード／ノートブック（第3版：データ取得から実運用まで）。（[ml4trading.io](https://ml4trading.io)）
- [Quantopian Lectures（アーカイブ）（英語）](https://github.com/quantopian/research_public) ![](https://shvyac.github.io/b/quantopian/research_public.svg) - ファクターやパイプラインの古典的な講義ノート。
- [J.P. Morgan Python Training（英語）](https://github.com/jpmorganchase/python-training) ![](https://shvyac.github.io/b/jpmorganchase/python-training.svg) - J.P. Morgan のビジネスアナリスト・トレーダー向けに作られた、Python による数値計算とデータ可視化の入門ノートブック。
- [Awesome LLM Quantitative Trading Papers（英語）](https://github.com/Tom-roujiang/Awesome-LLM-Quantitative-Trading-Papers) ![](https://shvyac.github.io/b/Tom-roujiang/Awesome-LLM-Quantitative-Trading-Papers.svg) - LLM ベース定量取引の論文集。
- [SSRN（英語）](https://papers.ssrn.com/) - ファイナンス・経済学のワーキングペーパー。

---

## 関連リスト

- [wilsonfreitas/awesome-quant（英語）](https://github.com/wilsonfreitas/awesome-quant) ![](https://shvyac.github.io/b/wilsonfreitas/awesome-quant.svg) - 広範なクオンツライブラリ／リソース。
- [paperswithbacktest/awesome-systematic-trading（英語）](https://github.com/paperswithbacktest/awesome-systematic-trading) ![](https://shvyac.github.io/b/paperswithbacktest/awesome-systematic-trading.svg) - システマティック取引の Awesome リスト。
- [wangzhe3224/awesome-systematic-trading（英語）](https://github.com/wangzhe3224/awesome-systematic-trading) ![](https://shvyac.github.io/b/wangzhe3224/awesome-systematic-trading.svg) - 大規模なシステマティック取引リスト。
- [georgezouq/awesome-ai-in-finance（英語）](https://github.com/georgezouq/awesome-ai-in-finance) ![](https://shvyac.github.io/b/georgezouq/awesome-ai-in-finance.svg) - ファイナンスにおける AI／深層学習。
- [AI4Finance-Foundation/Awesome_AI4Finance（英語）](https://github.com/AI4Finance-Foundation/Awesome_AI4Finance) ![](https://shvyac.github.io/b/AI4Finance-Foundation/Awesome_AI4Finance.svg) - AI4Finance の厳選リソース。
- [merovinh/best-of-algorithmic-trading（英語）](https://github.com/merovinh/best-of-algorithmic-trading) ![](https://shvyac.github.io/b/merovinh/best-of-algorithmic-trading.svg) - アルゴ取引プロジェクトのランキング系リスト。
- [tradingview/awesome-tradingview（英語）](https://github.com/tradingview/awesome-tradingview) ![](https://shvyac.github.io/b/tradingview/awesome-tradingview.svg) - TradingView 生態系リソース。
- [sindresorhus/awesome（英語）](https://github.com/sindresorhus/awesome) ![](https://shvyac.github.io/b/sindresorhus/awesome.svg) - Awesome のメタリスト。

---

## コントリビューション

コントリビューション歓迎です。リソース追加、リンク切れ修正、カテゴリ提案はプルリクエストでどうぞ。

**公式／ドキュメントの耐久性のある URL**、短い説明、継続的にメンテナンスされているプロジェクトを優先してください。製品名・団体名はそのまま。言語や地域が分かるように書くと親切です。本リストは**発見用のみ**（投資助言の体裁にしない）。可能なら `README.md` と `README.ja.md` の両方を更新してください。

---

## shvyac の awesome リスト

[shvyac](https://github.com/shvyac) が管理しているキュレーションリストの一覧:

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
