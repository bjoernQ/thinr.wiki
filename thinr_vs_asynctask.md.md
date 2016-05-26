# Thinr VS AsyncTask

Before comparing AsyncTask and Thinr (well - Thinr internally uses AsyncTask) let us see why you need something like AsyncTask at all. I will use the sample application to illustrate this.


We could do everything on the main thread. The body of onClick listener would look like this.
```java
                textView.setText(getApplicationContext().getString(R.string.loading_message));
                OkHttpClient client = new OkHttpClient();

                Request request = new Request.Builder()
                        .url("http://api.icndb.com/jokes/random")
                        .build();

                String qotd = null;
                try {
                    Response response = client.newCall(request).execute();
                    JSONObject json = new JSONObject(response.body().string());
                    qotd = json.getJSONObject("value").getString("joke");
                } catch (Exception e) {
                    qotd = null;
                }

                if (qotd != null) {
                    textView.setText(qotd);
                } else {
                    textView.setText(getApplicationContext().getString(R.string.error_message));
                }
```

To make this work you even have to set StrictMode to relaxed since IO isn't allowed on the main thread. After that it actually works.

The bad thing is you won't see the "Loading" message and the network call blocks the whole UI. If it really takes a long time you will see "Application not responding" dialogs and the UI will freeze until the network call is done. That is probably not what you want.

So let's use AsyncTask.

```java
                new AsyncTask<Void, Void, String>() {

                    @Override
                    protected String doInBackground(Void... params) {
                        OkHttpClient client = new OkHttpClient();

                        Request request = new Request.Builder()
                                .url("http://api.icndb.com/jokes/random")
                                .build();

                        try {
                            Response response = client.newCall(request).execute();
                            JSONObject json = new JSONObject(response.body().string());
                            return json.getJSONObject("value").getString("joke");
                        } catch (Exception e) {
                            return null;
                        }
                    }

                    @Override
                    protected void onPreExecute() {
                        textView.setText(getApplicationContext().getString(R.string.loading_message));
                    }

                    @Override
                    protected void onPostExecute(String qotd) {
                        if (qotd != null) {
                            textView.setText(qotd);
                        } else {
                            textView.setText(getApplicationContext().getString(R.string.error_message));
                        }

                    }
                }.execute();
```

That works really nice! You'll see the "Loading" message and the UI keeps responding during the network call! Seems to be perfect ..... Not really!

If there is a configuration change during the network call you won't see the result since the activity is recreated for you. Even worse - the AsyncTask will continue to run and hold an implicit reference to the destroyed activity which will result in a leak.

So you have to get rid of the implicit reference - you can do that my changing the anonymous inner implementation of AsyncTask into a static nested class. If you do that you have to pass the activity to that class and make sure you won't leak it. You also have to "reattach" the running AsyncTask to the activity after a configuration change.

All this will blow up the code - a lot. And doing it right is unfortunately not a "no brainer". There are quite a lot approaches you can find by doing a web search for it. Some of them are technically good - some of them are quite bad. But all have in common that you need to write a lot of very verbose code.

So now let us see how it looks like with Thinr. And remember: this code is leak free and handles configuration changes well.

```java
                Thinr.task(MainActivity.this, "getQOTD", MainActivity.class, Void.class)
                        .onMain((target, param) -> {
                            target.textView.setText(target.getApplicationContext().getString(R.string.loading_message));
                            return null;
                        })
                        .inBackground(
                                (appCtx, param, flowControl) -> {
                                    OkHttpClient client = new OkHttpClient();

                                    Request request = new Request.Builder()
                                            .url("http://api.icndb.com/jokes/random")
                                            .build();

                                    try {
                                        Response response = client.newCall(request).execute();
                                        JSONObject json = new JSONObject(response.body().string());
                                        return json.getJSONObject("value").getString("joke");
                                    } catch (Exception e) {
                                        return null;
                                    }
                                }
                        )
                        .endsOnMain((target, qotd) -> {
                            if (qotd != null) {
                                target.textView.setText(qotd);
                            } else {
                                target.textView.setText(target.getApplicationContext().getString(R.string.error_message));
                            }
                        })
                        .execute(null, "MainActivity");
```

It now looks a lot like the naive first implementation - readable and easy to understand. Just done right this time.