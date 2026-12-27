## ymka

I build automations, data pipelines and reports, and I repair the ones other people left behind. I work AI-first and spend most of my time checking what the code actually does.

Most of what I make for clients stays with the client, so GitHub shows a small part of it. The code I can open is below. The rest I can only tell you about, and I did, on [iymka.com/portfolio](https://iymka.com/portfolio/).

### Code you can open

- [wokwi-autoroute](https://github.com/i-ymka/wokwi-autoroute). Wokwi has no auto-router, so I wrote one. You give it the parts and the connections, it places them and routes every wire. It's on npm. [Why it exists](https://iymka.com/embedded/wokwi-autoroute/)
- [TQVaultAE-Linux](https://github.com/i-ymka/TQVaultAE-Linux). TQVault is where people keep their loot from the game Titan Quest, and it only ran on Windows. I kept the part that reads the save files and wrote the interface again for Linux. One wrong byte can ruin somebody's character, so there are 1,635 unit tests. [How the port went](https://iymka.com/software/tqvault-linux/)
- [eBay-parser](https://github.com/i-ymka/eBay-parser). Tell it what you're hunting and your top price. It keeps checking eBay UK and pings you when a match appears. [The client job behind it](https://iymka.com/scraping/ebay-listing-monitor/)
- [polymarket-btc-5m-strategy-tester](https://github.com/i-ymka/polymarket-btc-5m-strategy-tester). Tries a betting strategy on Polymarket's five-minute Bitcoin market with no real money. The sample run in its README wins 16 bets out of 17 and still ends 24 cents down.
- [maybank2ynab](https://github.com/i-ymka/maybank2ynab). Reads a Maybank PDF statement in your browser and puts the transactions into YNAB. The PDF never leaves your device. For Excel there's [Adds Up](https://iymka.com/web/bank-statement-converter/), built the same way.
- [comment-translator](https://github.com/i-ymka/comment-translator). A VS Code and Cursor extension that translates the comments, logs and print statements in a codebase with DeepL.
- [napari#9656](https://github.com/napari/napari/pull/9656). A fix in somebody else's project, an image viewer for Python: the Shapes path and polygon tests were flaky (issue #7960), now they are deterministic. Merged.

### Work that stays with the client

No repositories for these. Each title opens the whole story.

- [18% closer to the truth than the weather model it corrects.](https://iymka.com/ml/lake-effect-snowfall-model/) A snowfall forecast for a meteorologist near Lake Michigan, tested on eight winters it had never seen. Python, XGBoost, scikit-learn.
- [770,000 buildings in, 153 lonely ones out.](https://iymka.com/scraping/mountain-buildings-gis/) A client was looking for houses in the Italian Alps: above 1000 metres, facing the sun, no neighbours. Nobody sells that list. Python, OpenStreetMap, SRTM.
- [The model was fine. The app froze on every batch.](https://iymka.com/ml/image-classifier-at-scale/) 30,000 wildlife photos to sort, and the interface locked until the last one was done. Now the photos go through a queue and the app stays alive. Celery, Redis, Streamlit.
- [One dashboard for all the customers.](https://iymka.com/visualization/grafana-network-monitoring/) A network company runs one Grafana for many customers. Fix the dashboard once and it's fixed for everybody. Grafana, VictoriaMetrics.
- [The report counted things twice, and then it died.](https://iymka.com/visualization/qlik-report-repair/) Repaired on a copy first, then in the real one. Qlik Sense.
- [Every PO and invoice, from Monday into Xero, PDF and all.](https://iymka.com/automation/monday-xero-sync/) Nobody types the invoice a second time. Make, Monday.com, Xero.
- [Eight ad networks, and all eight were lied to.](https://iymka.com/tracking/shopify-pixels-ga4/) One sale counted as two, and some sales were worth $0. Now one sale is one sale. Voluum, Meta Conversions API.

There's more, sorted by trouble: [reports and dashboards](https://iymka.com/visualization/) · [automation](https://iymka.com/automation/) · [data from websites](https://iymka.com/scraping/) · [tracking](https://iymka.com/tracking/) · [websites](https://iymka.com/web/) · [forecasts and models](https://iymka.com/ml/) · [ESP32 and Arduino](https://iymka.com/embedded/)

### Two fixes I wrote down, one lost village, and a hotel in the school's dashboard

- [Why a monday.com mirror column comes out empty in your automation, and where the value is](https://iymka.com/articles/monday-mirror-column-empty/)
- [Show all dimension values in a Qlik Sense table, even with no data, even under section access](https://iymka.com/articles/qlik-sense-show-all-dimension-values/)
- [I lost a village in the Alps. How to check a report you didn't make](https://iymka.com/articles/lost-village-in-the-alps/)
- [One Grafana dashboard for many customers. I signed in as one of them and went looking for the others](https://iymka.com/articles/grafana-multi-tenant-dashboard/)

### And fourteen things of my own

They're all online, from a bank statement converter to bees that live at the bottom of your screen: [iymka.com/products](https://iymka.com/products/)

### If you need something built or repaired

Tell me what you're trying to get done, two lines are enough. If I can do it, you'll get a price and a date before I start. If you don't need me, I'll say so.

I take work by the month or one job at a time. I work remotely from Malaysia, and I'm around for the whole working day in Europe and the morning in New York.

[iymka.com](https://iymka.com/) · [LinkedIn](https://www.linkedin.com/in/aleksandra-tarskaia)
