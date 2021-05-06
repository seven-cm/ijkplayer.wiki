使用 bilibili_player 分支
功能:实现缓慢的累计追帧,核心靠options?.setPlayerOptionIntValue(600, forKey: "max_cached_duration")这个值做保证,追帧到600就不再追
ios端编译:
cd ijkplayer
./init-ios.sh
./init-ios-openssl.sh
cd ios
./compile-openssl.sh clean
./compile-ffmpeg.sh clean
./compile-openssl.sh all
./compile-ffmpeg.sh all
用 Xcode 開啟 ios/IJKMediaPlayer/IJKMediaPlayer.xcodeproj

配置参数如下:
#if DEBUG
IJKFFMoviePlayerController.setLogLevel(k_IJK_LOG_DEBUG)
IJKFFMoviePlayerController.checkIfFFmpegVersionMatch(true)
#else
IJKFFMoviePlayerController.setLogLevel(k_IJK_LOG_INFO)
#endif
let options = IJKFFOptions.byDefault()
options?.setOptionIntValue(500, forKey: "analyzemaxduration", of: kIJKFFOptionCategoryFormat)
options?.setOptionIntValue(1024 * 16*3, forKey: "probesize", of: kIJKFFOptionCategoryFormat)
options?.setOptionIntValue(1, forKey: "flush_packets", of: kIJKFFOptionCategoryFormat)
options?.setOptionIntValue(0, forKey: "http-detect-range-support", of: kIJKFFOptionCategoryFormat)
options?.setOptionValue("tcp", forKey: "rtsp_transport", of: kIJKFFOptionCategoryFormat)
options?.setOptionIntValue(1, forKey: "rtmp_buffer", of: kIJKFFOptionCategoryFormat)
options?.setOptionIntValue(1000, forKey: "rtmp_buffer_size", of: kIJKFFOptionCategoryFormat)

options?.setOptionIntValue(1, forKey: "enable-accurate-seek", of: kIJKFFOptionCategoryPlayer)
options?.setOptionIntValue(1, forKey: "framedrop", of: kIJKFFOptionCategoryPlayer)
options?.setOptionIntValue(0, forKey: "videotoolbox", of: kIJKFFOptionCategoryPlayer)
options?.setOptionIntValue(1, forKey: "mediacodec-hevc", of: kIJKFFOptionCategoryPlayer)
options?.setOptionIntValue(0, forKey: "mediacodec", of: kIJKFFOptionCategoryPlayer)
options?.setOptionIntValue(0, forKey: "mediacodec-auto-rotate", of: kIJKFFOptionCategoryPlayer)
options?.setOptionIntValue(0, forKey: "mediacodec-handle-resolution-change", of: kIJKFFOptionCategoryPlayer)
options?.setOptionIntValue(1, forKey: "fast", of: kIJKFFOptionCategoryPlayer)

options?.setCodecOptionIntValue(0, forKey: "skip_loop_filter")
options?.setCodecOptionIntValue(1, forKey: "skip_frame")


//isLive表示是直播还是点播
if (isLive) {
// Param for living
options?.setPlayerOptionIntValue(600, forKey: "max_cached_duration")
options?.setPlayerOptionIntValue(1, forKey: "infbuf")
options?.setPlayerOptionIntValue(0, forKey: "packet-buffering")
} else {
// Param for playback
options?.setPlayerOptionIntValue(0, forKey: "max_cached_duration")
options?.setPlayerOptionIntValue(0, forKey: "infbuf")
options?.setPlayerOptionIntValue(1, forKey: "packet-buffering")
}