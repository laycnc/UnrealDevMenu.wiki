

# Adapterに関して

DevMenuの入力を行う項目(InputSliderやInputIntなど)に対して値を参照する対象を指定する為の機構です。  


## UDevMenuAdapter{型名}を既定クラスを用意する(#1)


```cpp

// UDevMenuAdapterを継承して専用型を用意する
UCLASS(Abstract, Const, Blueprintable)
class UDevMenuAdapterXXXX : public UDevMenuAdapter
{
	GENERATED_UCLASS_BODY()
public:
	// 値が設定された時に呼ばれる関数を用意する
	UFUNCTION(BlueprintNativeEvent, Category = "DevMenu")
	void SetValue(UDevMenuSubsystem* InSubsystem, XXXX NewValue) const;
	// 値の取得する時に呼ばれる関数を用意する
	UFUNCTION(BlueprintNativeEvent, Category = "DevMenu")
	XXXX GetValue(UDevMenuSubsystem* InSubsystem) const;
};

```

*UDevMenuAdapter*を継承して専用の型を用意する必要があります。  
*SetValue*関数と*GetValue*関数をBlueprintNativeEventで定義する必要があります。  
UDevMenuAdapterは基本的にInstancedでアセットに紐づいたObjectとして生成されます。  
その為、Worldに所属していません。
引数に*WorldContext*としてアクセスする為の値を渡す用にして下さい。  


## デバッグパラメータの値を参照する方法  

```cpp

/**
 * デバッグパラメータ整数型参照アダプター
 */
UCLASS()
class UDevMenuAdapterInt_DevMenuParam : public UDevMenuAdapterInt
{
	GENERATED_UCLASS_BODY()
public:
	// 値が設定された
	virtual void SetValue_Implementation(UDevMenuSubsystem* Subsystem, int32 NewValue) const override
	{
		// デバッグパラメータシステムを取得する
		auto* DevParamSystem = UDevParamSubsystem::Get(InSubsystem);
		if ( DevParamSystem )
		{
			// デバッグパラメータに値を反映させる
			DevParamSystem->SetValueByInt32(ParamId, NewValue);
		}
	}
	// 値の取得
	virtual int32 GetValue_Implementation(UDevMenuSubsystem* Subsystem) const override
	{
		int32               Result         = 0; 
		// デバッグパラメータシステムを取得する
		auto* DevParamSystem = UDevParamSubsystem::Get(InSubsystem);
		if ( DevParamSystem )
		{
			// デバッグパラメータの値を取得する
			DevParamSystem->GetValueByInt32(ParamId, Result);
		}
		return Result;
	}
private:
	// デバッグパラメータを指定するGameplayTag
	UPROPERTY(EditAnywhere, meta = (Categories = "DevMenuParam"), Category = "DevMenu")
	FGameplayTag ParamId;
};

```

#1で実装したAdapterを継承して、該当型のAdapterとデバッグパラメータを実装するようにして下さい。  
*[UDevParamSubsystem](https://github.com/laycnc/UnrealDevMenu/blob/main/Source/UnrealDevMenu/Classes/DevParamSubsystem.h)*経由でデバッグパラメータをアクセスする処理をGet処理とSet処理に実装して下さい。  

# FDevMenuBindingを使って関数を呼び出す方法

![デバッグメニューアセットの作成](./img/devmenu/BindingSelect.gif)

詳細タブで*関数ライブラリクラス*と*関数名*を選択する機能を提供するAPIです。  
**FDevMenuBinding**を扱う事で内部的にリフレクションを使って関数を呼び出す事が出来る機能を提供出来ます。  


## 詳細タブで入力候補をフィルタリングする


```cpp

UDevMenuAdapterInt_BindingFunc::UDevMenuAdapterInt_BindingFunc(
	const FObjectInitializer& ObjectInitializer)
	: Super(ObjectInitializer)
{
	// 引数+戻り値をコンストラクタで記述する必要があります。
	// "A"Actor,"U"Object,"F"Structと接頭辞は付けるようにして下さい。
	Getter.FunctionArgsType.Add(TEXT("UObject*"));
	Getter.FunctionArgsType.Add(TEXT("int32"));
}

```

関数を呼び出す為の*FDevMenuBinding*をUPROPERTYで定義して扱うようにして下さい。  
コンストラクタ側で*FunctionArgsType*に引数＋戻り値の型を指定する必要があります。  


## 関数の呼び出し方法

### Blueprintの引数

![デバッグメニューアセットの作成](./img/devmenu/BlueprintLibraryArgsDescription.png)

ブループリント関数ライブラリの引数の最後にWorldContextが非表示で定義されています。  
引数の事も考慮して設定が必要になります。  
上の画像の時には↓の用に引数構造体を用意して渡す必要があります。  


```cpp

struct FArgs
{
	bool NewParam;
	bool NewParam1;
	bool NewParam2;
	UObject* WorldContext;
	bool NewParam3; // return value
};

```

### C++の引数

```cpp

struct Z_Construct_UFunction_UXXXXXXXXXXX_ZZZZZZZZZZZZZZ_Statics
{
	struct XXXXXXXXXXX_eventZZZZZZZZZZZZZZ_Parms
	{
		const UObject* InWorldContext;
		int32 ReturnValue;
	};

```

> Intermediate/Build/Win64/UnrealGame/Inc/{モジュール名}/{関数ライブラリファイル}.gen.cpp

Intermediateフォルダに.gen.cppファイルがビルドを行うと自動生成されます。  
そのファイル内に引数を定義した構造体が定義されているので、それを参照するようにして下さい。  

### 実際の扱い

```cpp

// 値の取得
int32 UDevMenuAdapterInt_BindingFunc::GetValue_Implementation(
    UDevMenuSubsystem* InSubsystem) const
{
	struct FArgs
	{
		const UObject* WorldContext;
		int32          Result;
	};

	FArgs Args        = {};
	Args.WorldContext = InSubsystem;

	// イベントの実行
	Getter.Invoke(&Args);

	return Args.Result;
}

```

*FDevMenuBinding::Invoke*関数を呼び出す事で関数を呼び出す事が出来ます。  
引数には前項で説明した引数を参考に引数構造体を定義してポインタを渡す必要があります。  