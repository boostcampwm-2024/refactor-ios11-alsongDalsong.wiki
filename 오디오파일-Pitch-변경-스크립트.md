# 사용예시

## 데이터셋

<img width="915" alt="image" src="https://github.com/user-attachments/assets/6186251f-2ef7-442a-902b-78f9cbbb4074" />

### 실행파일 만들기 

데이터셋 위치에 있을 필요 없고 해당 스크립트 저장위치에서 실행하면 됩니다

```bash
swiftc [파일이름] -o [생성할 실행파일의 이름]
```

## `swiftc augmenter.swift -o augmenter`로 실행 했을때의 결과
<img width="1032" alt="image" src="https://github.com/user-attachments/assets/8e94a43f-e421-4c5e-9c01-5baf24451c68" />

## 터미널 예시
<img width="597" alt="image" src="https://github.com/user-attachments/assets/5f704711-8564-4a48-a23c-0e9f313a5e02" />

## 스크립트 실행 후 데이터셋 디렉토리 상태
<img width="915" alt="image" src="https://github.com/user-attachments/assets/3fb0b971-98f0-41e7-95a4-55a1adf02ff0" />

## 증강 데이터 폴더 내부
<img width="915" alt="image" src="https://github.com/user-attachments/assets/e67633f1-1063-447f-b6ef-3d1c05f5fff9" />


# 스크립트 

```swift
import AVFoundation

func processAudio(inputURL: URL, outputURL: URL, pitch: Float) throws {
    let engine = AVAudioEngine()
    let playerNode = AVAudioPlayerNode()
    let timePitchNode = AVAudioUnitTimePitch()

    timePitchNode.pitch = pitch

    // 피치 변화에 맞춰 속도 조정
//    let speedAdjustmentFactor: Float = 1.0 + (pitch / 1200.0)
    let speedAdjustmentFactor: Float = 1.088

    timePitchNode.rate = speedAdjustmentFactor

    engine.attach(playerNode)
    engine.attach(timePitchNode)

    let inputFile = try AVAudioFile(forReading: inputURL)
    let inputFormat = inputFile.processingFormat
    engine.connect(playerNode, to: timePitchNode, format: inputFormat)
    engine.connect(timePitchNode, to: engine.mainMixerNode, format: nil)

    let outputFormat = engine.mainMixerNode.outputFormat(forBus: 0)
    try engine.enableManualRenderingMode(.offline, format: outputFormat, maximumFrameCount: 4096)

    playerNode.scheduleFile(inputFile, at: nil, completionHandler: nil)
    try engine.start()
    playerNode.play()

    print("filelength:\(inputFile.length)")
    let inputDuration = Double(inputFile.length) / inputFile.processingFormat.sampleRate
    let adjustedDuration = inputDuration / Double(speedAdjustmentFactor)

    let adjustedFrameCount = AVAudioFrameCount(adjustedDuration * inputFile.processingFormat.sampleRate)

    guard let buffer = AVAudioPCMBuffer(pcmFormat: engine.manualRenderingFormat,
                                        frameCapacity: engine.manualRenderingMaximumFrameCount)
    else {
        fatalError("PCM 버퍼 생성 실패")
    }

    let outputFile = try AVAudioFile(forWriting: outputURL, settings: outputFormat.settings)
    var remainingFrames = adjustedFrameCount

    while remainingFrames > 0 {
        let framesToRender = min(engine.manualRenderingMaximumFrameCount, AVAudioFrameCount(remainingFrames))
        let status = try engine.renderOffline(framesToRender, to: buffer)

        switch status {
        case .success:
            try outputFile.write(from: buffer)
            remainingFrames -= AVAudioFrameCount(buffer.frameLength)
        case .insufficientDataFromInputNode:
            break
        case .cannotDoInCurrentContext:
            continue
        case .error:
            throw NSError(domain: "ManualRendering", code: -1,
                          userInfo: [NSLocalizedDescriptionKey: "오프라인 렌더링 중 오류 발생"])
        @unknown default:
            fatalError("알 수 없는 렌더링 상태 발생")
        }
    }

    playerNode.stop()
    engine.stop()
    engine.disableManualRenderingMode()
}

let arguments = CommandLine.arguments

let directoryPath = arguments[1]

let fileManger = FileManager.default
let filelist = try fileManger.contentsOfDirectory(atPath: directoryPath)
print(filelist)

let pitchRanges: [String: Float] = ["-3": -300, "-2": -200, "-1": -100, "+1": 100, "+2": 200, "+3": 300]

for filename in filelist {
    if !filename.hasSuffix("mp3"), !filename.hasSuffix("m4a") {
        print("제낌")
        continue
    }
    let filenameWithoutExtension = String(filename.dropLast(4))

    let inputURL = URL(fileURLWithPath: "\(directoryPath)/\(filename)")

    if !fileManger.fileExists(atPath: directoryPath + "/augmented_data") {
        print("디렉토리 생성")
        try fileManger.createDirectory(atPath: directoryPath + "/augmented_data", withIntermediateDirectories: false)
    }

    for pitch in pitchRanges {
        let outputURL = URL(fileURLWithPath: "\(directoryPath)/augmented_data/\(filenameWithoutExtension)(\(pitch.key)).m4a")
        do {
            try processAudio(inputURL: inputURL, outputURL: outputURL, pitch: pitchRanges[pitch.key]!)
            print("\(filenameWithoutExtension)(\(pitch.key)).m4a 생성완료")
        } catch {
            print("오디오 처리 중 오류 발생: \(error)")
        }
    }
}
```