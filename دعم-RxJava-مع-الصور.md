<p dir="rtl">اضافة لمكتبة MediaPicker تسمح لك باستقبال <code>observable</code> من <code>ImagePickerBuilder</code> بدلا من استقبال مسار الصور عن طريق <code>OnActivityResult</code> . </p>

<p dir="rtl">لإستخدام اضافة RxJava يجب عليك تضمين <code>MediaPicker:rxjava</code> من خلال الـ <code>dependency</code> ومن ثم استقبال الـ <code>observable</code> من خلال كلاس <code>ImagePickerHelper</code></p>

<p dir="rtl"><strong>Gradle</strong></p>

<pre dir="ltr"><code class="gradle">dependencies {
    compile 'net.alhazmy13.MediaPicker:rxjava:(Last_version)'
}
</code></pre>

<pre dir="ltr"><code class="Java">  new ImagePickerHelper(
        new ImagePicker.Builder(Context)
                ...)
                .getObservable()
                .subscribe(new Subscriber&lt;List&lt;String&gt;&gt;() {
                    @Override
                    public void onCompleted() {
                        Log.d(TAG, &quot;onCompleted() called with: &quot; + &quot;&quot;);
                    }

                    @Override
                    public void onError(Throwable e) {
                        Log.d(TAG, &quot;onError()&quot;);
                    }

                    @Override
                    public void onNext(List&lt;String&gt; imagePaths) {
                        Log.d(TAG, &quot;onNext() &quot;);
                    }
                });
</code></pre>