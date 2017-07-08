このページではModelの機能について簡単に説明する。

# アプリケーションのデータ保存方法

## 注意
今回のターゲットではアプリケーションの本体機能をBizLogicという名前にしている。

## 再起動時のデータ引継ぎ
不揮発領域にアプリケーションデータを保存する。
1. バックグラウンド移行時
1. ページコミット時

## ページ間のデータ引継ぎ
共有メモリでアプリケーションの本体を実現する。
1. 画面遷移時にアプリケーションからViewModelを生成
2. ViewModelの実体はアプリケーションにある
3. ページ表示中のデータ変更はリアルタイムでアプリケーションに反映されている

# 不揮発領域からロード
OS依存部のAPIを使用してファイルからインスタンスを生成するコードをstatic関数で用意する。
アプリケーションが生存しているのか判定するのはViewが行う。（詳細はViewのページで）

        public static async Task<BizLogic> LoadBizLogicAsync(INativeCall nc)
        {
            System.Diagnostics.Debug.WriteLine(FORMAT, new[] { "LoadBizLogicAsync START" });

            BizLogic result;
            var json = await nc.LoadFileAsync(Key);
            if (json == null)
            {
                result = new BizLogic();
            }
            else
            {
                try
                {
                    using (var ms = new MemoryStream(Encoding.UTF8.GetBytes(json)))
                    {
                        var ser = new DataContractJsonSerializer(typeof(BizLogic));
                        result = ser.ReadObject(ms) as BizLogic;
                    }

                }
                catch (Exception ex)
                {
                    System.Diagnostics.Debug.WriteLine(ex.ToString());
                    //await nc.ShowAlertAsync("Exception", ex.Message, "OK", null);
                    result = new BizLogic();
                }
            }
            // 生成したインスタンスに引数を渡す
            result._nc = nc;

            System.Diagnostics.Debug.WriteLine(FORMAT, new[] { "LoadBizLogicAsync END" });

            return result;
        }

* 注意　DataContractJsonSerializerはCommunityではライセンスの関係で使用できない。Json.Netを代替品として使用する。

# ViewModelを取り出す
Viewが新しく生成された時にアプリケーションからViewModelを取り出す。
過去に画面が使用されていた場合はViewModelは前回表示時点の値で再利用される。

        public T GetViewModel<T>() where T : BaseViewModel, new()
        {
            T instance;
            if (_Instances.ContainsKey(typeof(T)))
            {
                // 過去に生成されたインスタンスが生きている
                instance = _Instances[typeof(T)] as T;
            }
            else
            {
                // 再起動後に初めて生成する
                instance = CreateViewModel<T>();
                instance._BizLogic = this;
                if (typeof(T) != typeof(ConfirmViewModel))
                {
                    _Instances.Add(typeof(T), instance);
                }
            }
            return instance;
        }

# ViewModelを生成する
アプリケーションはコミット済みのViewModelを保持している。
Viewが初めて生成されるケースでは、新しく生成されるViewModelには、コミット済みのViewModelから内容をコピーされる。

        private T CreateViewModel<T>() where T : BaseViewModel, new()
        {
            // 保存情報がある場合はクローンを作成して渡す
            if (typeof(T) == typeof(MainViewModel))
            {
                return DeepCopy<MainViewModel>(_SavedMainViewModel) as T;
            }
            else if (typeof(T) == typeof(NameViewModel))
            {
                return DeepCopy<NameViewModel>(_SavedNameViewModel) as T;
            }
            else if (typeof(T) == typeof(BirthViewModel))
            {
                return DeepCopy<BirthViewModel>(_SavedBirthViewModel) as T;
            }
            else if (typeof(T) == typeof(AddressViewModel))
            {
                return DeepCopy<AddressViewModel>(_SavedAddressViewModel) as T;
            }
            else if (typeof(T) == typeof(ConfirmViewModel))
            {
                // 確認画面は保存する必要はない
                return CreateConfirmViewModel() as T;
            }
            // 保存情報がない場合はそのまま渡す
            return new T();
        }


