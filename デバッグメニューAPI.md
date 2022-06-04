

# Adapterに関して

DevMenuの入力を行う項目(InputSliderやInputIntなど)に対して値を参照する対象を指定する為の機構です。  


## UDevMenuAdapter{型名}を既定クラスを用意する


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



# DevMenuの関数を扱う方法


```cpp

UCLASS(Category = "Input", meta = (DisplayName = "Button"))
class UDevMenuButton : public UDevMenuItemBase
{
	GENERATED_UCLASS_BODY()

public:
	// ボタンが押された時のコールバック
	UPROPERTY(EditAnywhere, Category = "DevMenu")
	FDevMenuBinding Callback;
};

```

ボタンやGetterやSetterなどでBlueprintLibrary(static関数)扱う場合には*FDevMenuBinding*をUPROPERTYで定義して扱うようにして下さい。  

```cpp

UDevMenuAdapterInt_BindingFunc::UDevMenuAdapterInt_BindingFunc(
	const FObjectInitializer& ObjectInitializer)
	: Super(ObjectInitializer)
{
	// Getterの引数の設定
	Getter.FunctionArgsType.Add(TEXT("UObject*"));
	Getter.FunctionArgsType.Add(TEXT("int32"));
}

```

コンストラクタ側で*FunctionArgsType*に引数＋戻り値の型を指定する必要があります。  

>> ※UE5.02の話です
>> int GetHoge( int, float, UObject* WorldContext )
>> 基本的には、Blueprint関数ライブラリのWorldContextは引数の最後に自動的に追加されます。  
