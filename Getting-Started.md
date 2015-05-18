**Setup**

For using a AndroidShakeDetector, call to helper class in your activity or fragment on this way:

```
    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        ShakeDetectorHelper.getInstance().startShakeDetector(this, 
                new ShakeDetectorListener() {
                    public void shakeDetected() {
                      // device is shaking!
                    }
                });
    }
    
    @Override
    protected void onDestroy() {
        super.onDestroy();
        ShakeDetectorHelper.getInstance().stopShakeDetector();
    }
```