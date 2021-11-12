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
atest android.video.cts.VideoEncoderDecoderTest#testAvcGoog0Qual0720x0480 \
      android.video.cts.VideoEncoderDecoderTest#testAvcGoog0Qual1280x0720 \
      android.video.cts.VideoEncoderDecoderTest#testAvcGoog0Qual1920x1080 \
      android.media.cts.EncodeDecodeTest#testVP8EncodeDecodeVideoFromSurfaceToSurface720p \
      android.media.cts.EncodeDecodeTest#testEncodeDecodeVideoFromPersistentSurfaceToSurface720p \
      android.media.cts.EncodeDecodeTest#testVP8EncodeDecodeVideoFromPersistentSurfaceToSurface720p
```

## LibCamera

```
atest VtsHalCameraProviderV2_4TargetTest \
      VtsHalCameraServiceV2_0TargetTest
```

## Codecs

```
atest vts_mediaCodecs_validate_test \
      vts_mediaProfiles_validate_test \
      VtsHalMediaC2V1_0TargetAudioDecTest \
      VtsHalMediaC2V1_0TargetVideoEncTest \
      VtsHalMediaC2V1_0TargetVideoDecTest \
      VtsHalMediaC2V1_0TargetComponentTest
```