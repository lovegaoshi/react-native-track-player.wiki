Native android example (KotlinAudio): 
- run `yarn; yarn build; cd example; yarn; cd android; ./gradlew generateCodegenArtifactsFromSchema --rerun-tasks --info`

- open RNTP/android with android studio

Native apple example (SwiftAudioEx): open RNTP/ios/Example/example.xcodej with xcode

RN example: open RNTP/example/android with android studio or RNTP/example/ios with xcode

- run `yarn; yarn build; cd example; yarn; cd ios; pod install; cd ..; yarn start`

use APM for development:

"react-native-track-player": "link:../react-native-track-player",