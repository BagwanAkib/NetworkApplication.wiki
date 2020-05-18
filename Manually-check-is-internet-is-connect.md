# Check internet state in android

There is 2nd way what i mentioned in this git repository, are as follows:

> **Manually check is internet is connect**

bellow function will return `true` if internet is connected `false` if internet is not connected.
```java
    public boolean checkInternet() {
        ConnectivityManager manager = (ConnectivityManager) this.getSystemService(Context.CONNECTIVITY_SERVICE);
        /* previous way of doing it*/
        NetworkInfo ni = null;
        if (manager != null) {
            ni = manager.getActiveNetworkInfo();
        }
        return (ni != null && ni.isConnected());
    }
```





