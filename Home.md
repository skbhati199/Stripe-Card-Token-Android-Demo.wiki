Welcome to the Stripe-Card-Token-Android-Demo wiki!

## # Step 1. Add this code in `MyApplication` method `onCreate`
`PaymentConfiguration.init(
            "pk_test_sXXXXXXXXXXXXXXXXX"
        );`

## # Step 2. Add in layout xml

`<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    tools:context=".MainActivity">





        <androidx.cardview.widget.CardView
            app:cardElevation="8dp"
            android:layout_width="match_parent"
            android:layout_height="wrap_content">

            <LinearLayout
                android:layout_margin="20dp"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:orientation="vertical">

                <com.google.android.material.textfield.TextInputLayout
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content">

                    <EditText
                        android:id="@+id/card_holder_name_value"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:hint="Card holder name" />

                </com.google.android.material.textfield.TextInputLayout>

                <com.stripe.android.view.CardMultilineWidget
                    android:id="@+id/card_layout"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content" />

            </LinearLayout>

        </androidx.cardview.widget.CardView>




    <Button
        android:id="@+id/add_cart_button"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Add Card"
        android:background="#3F51B5"
        android:textColor="#FFFFFF"
        android:padding="2dp"
        android:textAppearance="@style/TextAppearance.AppCompat.Display1"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintRight_toRightOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

</LinearLayout>`

## # Step 3. Add this code in `MainActivity` 

`        stripe = Stripe(this, "pk_test_51GyGYgEWM6xUnQggT5EHOCsB8Is7C1caLRBaD6A2S2mNW2msHQskU810F9hEhoKoT22cec4vHuIsrsoXCYmVr6pK00JN5v3KsO")
`

## # Step 4. Add this code in the button click listener

`if (card_layout.validateAllFields()) {
                var card: Card = card_layout.card!!
                stripe.createToken(
                        card,
                        "pk_test_sXXXXXXXXXXXXXXXXX",
                        object : TokenCallback {
                            override fun onSuccess(token: Token) {
                                Log.d("Card token", token.id.toString())
                            }
                            override fun onError(error: Exception) {
                                Log.d("Stripe", error.localizedMessage)
                            }
                        })
            }`


### **Thank you.**

