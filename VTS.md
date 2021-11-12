# Vendor Test Suite (VTS)

https://source.android.com/compatibility/vts

- Continue failed VTS:
```
$ vts-tradefed
list results
run retry --retry <initial results index> --retry-type NOT_EXECUTED
```

## Minigbm

`atest VtsHalGraphicsMapperV4_0TargetTest`

#### Suggested by Gurchetan Singh (Chromium OS) for minigbm testing:

```
atest android.video.cts.VideoEncoderDecoderTest#testAvcGoog0Qual0720x0480
atest android.video.cts.VideoEncoderDecoderTest#testAvcGoog0Qual1280x0720
atest android.video.cts.VideoEncoderDecoderTest#testAvcGoog0Qual1920x1080
atest android.media.cts.EncodeDecodeTest#testVP8EncodeDecodeVideoFromSurfaceToSurface720p
atest android.media.cts.EncodeDecodeTest#testEncodeDecodeVideoFromPersistentSurfaceToSurface720p
atest android.media.cts.EncodeDecodeTest#testVP8EncodeDecodeVideoFromPersistentSurfaceToSurface720p
```

## LibCamera

```
atest VtsHalCameraProviderV2_4TargetTest
atest VtsHalCameraServiceV2_0TargetTest
```
