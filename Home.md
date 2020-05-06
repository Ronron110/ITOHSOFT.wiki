Welcome to the ITOHSOFT wiki!

ノート
----

2020/05/06 物理入力を論理入力にするロジック
----

アナログスティックの感度は外部デバイスに依存するので、それに依存しない感度の調整をソフト側で実装できるようにする。
```
    物理入力

        deadZone = 0.1  // 物理側のデッドゾーン
        axisRnage = 0.1 // 有効入力領域の割合
        デッドゾーンから外に何パーセント以上の入力があったら有効とみなす

                   D E      // Deadzone / EffectiveZone
        +----------+-+----------//-----+ 1.0
        |          | |
        0 --------0.1|
                     |
                    0.11
                   |->|

        deadZone / axisRange は config とかで変更できるようにすれば、
        Sensitivity （ハード）をソフト側にもって来れる

    物理入力を論理入力に変換するロジック

    phy は物理入力 (Input.Vertical)
    log は論理入力
    T は論理入力が目標値に動くための変化量

        // ＋の有効域
        if(phy.Vertical > effectiveZone)
        {
            // 論理入力の値を加算（タイムスケール）
            log.Vertical += T / timeScale
            if(log.Vertical > 1.0f)     log.Vertical = 1.0f // 飽和
        // －の有効域
        }
        else if(phy.Vertical < -effectiveZone)
        {
            // 今のところ何もなし
        }
        // 絶対値がデッドゾーン未満（ニュートラル）
        else if(Mathf.abs(phy.Vertical) < deadZone)  // neutral
        {
            // 論理入力を原点の方向に移動させる
            float prev = log.Vertical
            log.Vertical += (T / timeScale) * (-Mathf.Sign(log.Vertical))
            if(log.Vertical * prev < 0.0f)     log.Vertical = 0.0f // 飽和
        }

    // 論理入力が 1 なら Forward
    if(log.Vertical >= 1.0f)    message |= kForward;
```

2020/05/04 シーン遷移とフォルダ構成
----
```
    Scenes/
        Boot.unity
        OutGame/
            Splash.unity
                Logo
                Title
        InGame/
            Scenario/
                [Prologue.unity]
                Stage1.unity
                Stage2.unity
```

2020/05/03 入力ソース
----
```
        ＝＝＝＝＝＝＝＝
        Mode = (走りモードになったかどうか）？ Run : Walk
        if(入力ソース (前進してる場合））
        {
            State = Mode == Run ? kRun : kWalk
        }
        else (前進してない)
        {
            State = Idle
        }

        if(入力ソース（右旋回）)
        {
        
        }
        else if(入力ソース（左旋回））
        {
        
        }
        ＝＝＝＝＝＝＝＝

        入力ソース
            出力すべきもの
                走り要求    左Shift
                前進        W
                右旋回      D
                左旋回      A
                （振り返り）(S)

```