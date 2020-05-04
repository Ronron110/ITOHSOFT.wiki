Welcome to the ITOHSOFT wiki!

ノート
----

2020/05/04 シーン遷移とフォルダ構成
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