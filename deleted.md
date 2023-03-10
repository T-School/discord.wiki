# Bot稼働プログラム手順書

## Bot稼働プログラムを実行する

1. [Actionsタブ](https://github.com/T-School/discord/actions) > [discord_voice_notification](https://github.com/T-School/discord/actions/workflows/main.yml)を選択し、 **Run workflow** を開く。
2. `Branch: main`が選択された状態で  **Run workflow** を押す。![スクリーンショット 2023-02-21 2 28 34](https://user-images.githubusercontent.com/124703109/220170364-cf30a343-47c9-4afe-807b-d6da72b47e3f.png)
3. 実行が開始されるので、同じ画面でしばらく待って、　**workflowでエラーが出ないこと** と **BotがDiscordサーバーの「オンライン」状態となる** ことを確認する。
    - このような表示になっていれば正常に稼働中となっている。![スクリーンショット 2023-02-21 2 34 43](https://user-images.githubusercontent.com/124703109/220171031-3ad7463a-1452-4a14-ae2e-f7ea11410cd0.png)

## 停止させる

実行中のworkflowのメニューを開き、 **Cancel run** を押す。しばらく待つと停止される。  
workflowの停止後、数分待つとBotも「オフライン」状態になる。
![スクリーンショット 2023-02-21 2 34 57](https://user-images.githubusercontent.com/124703109/220171398-2d4e5192-d5db-42af-a5ef-449a1f267c72.png)