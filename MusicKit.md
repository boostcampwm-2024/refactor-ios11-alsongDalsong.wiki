클라이언트 프레임워크 
Apple Music Catalog에 접근하는 API 뿐만 아니라 관련된 SwiftUI View를 제공

1. Swift (iPhone, Mac, iPad ...)
2. Web
3. Android

[Certificates, Identifiers & Profiles](https://developer.apple.com/account/resources)에서 토큰을 활성화 하여 사용 가능
1번을 제외한 2,3번은 추가적인 인증 요청 필요.

## PlayableMusicItems

### Song
<img width="1455" alt="image" src="https://github.com/user-attachments/assets/e4279997-b3f5-4706-a525-877331bdcb82" />

### Album
<img width="1231" alt="image" src="https://github.com/user-attachments/assets/ab43eb07-1ddc-48ae-a804-ee96728a848e" />

### Playlist
<img width="1475" alt="image" src="https://github.com/user-attachments/assets/3921ec58-8d41-4e9e-9186-bd9f793f725c" />

### Station
<img width="1484" alt="image" src="https://github.com/user-attachments/assets/010ae168-7456-4b07-892b-d75d927f7908" />

### Track (Album, Playlist를 이용한 접근을 할 시에, Song과는 약간 다름. Track은 Album, Playlist와의 Relation을 가진 반면 Song은 단독적인 개체임)
<img width="1480" alt="image" src="https://github.com/user-attachments/assets/428c3298-1207-4d47-8c09-01c91dcf72ed" />

### RecentlyPlayedMusicItem (최근 검색한 목록)
<img width="1243" alt="image" src="https://github.com/user-attachments/assets/90a670dd-0a6c-4787-a953-0bf195ddb6a4" />

## 검색을 통해 가져오기

### 검색 결과 가져오는 방법

`MusicCatalogSearchRequest` 구조체에 있는 `response()`를 통해 `MusicCatalogSearchResponse`를 가져옴
limit등을 통해 검색 값 갯수 조절 가능
offset으로 몇번째 값을 가져올 지 조정 가능 -> 페이지 네이션으로 활용 가능

```swift
var request = MusicCatalogSearchRequest(term: "검색어", types: [Song.self, Album.self, Artist.self])
let searchResponse = try await searchRequest.response()
```

### MusicCatalogSearchRequest

```swift
public struct MusicCatalogSearchRequest {

    public init(term: String, types: [any MusicCatalogSearchable.Type])

    public let term: String

    public var types: [any MusicCatalogSearchable.Type] { get }

    public var limit: Int?

    public var offset: Int?

    @available(iOS 16.0, macOS 13.0, tvOS 16.0, watchOS 9.0, visionOS 1.0, *)
    public var includeTopResults: Bool

    public func response() async throws -> MusicCatalogSearchResponse

	
}
```

### MusicCatalogSearchResponse

```swift
public struct MusicCatalogSearchResponse : Equatable, Hashable {

    /// A collection of albums.
    public let albums: MusicItemCollection<Album>

    /// A collection of artists.
    public let artists: MusicItemCollection<Artist>

    /// A collection of curators.
    @available(iOS 15.4, macOS 12.3, tvOS 15.4, watchOS 9.0, visionOS 1.0, *)
    public let curators: MusicItemCollection<Curator>

    /// A collection of music videos.
    @available(iOS 15.4, macOS 12.3, tvOS 15.4, watchOS 9.0, visionOS 1.0, *)
    public let musicVideos: MusicItemCollection<MusicVideo>

    /// A collection of playlists.
    public let playlists: MusicItemCollection<Playlist>

    /// A collection of radio shows.
    @available(iOS 15.4, macOS 12.3, tvOS 15.4, watchOS 9.0, visionOS 1.0, *)
    public let radioShows: MusicItemCollection<RadioShow>

    /// A collection of record labels.
    public let recordLabels: MusicItemCollection<RecordLabel>

    /// A collection of songs.
    public let songs: MusicItemCollection<Song>

    /// A collection of stations.
    public let stations: MusicItemCollection<Station>

    /// A collection of top results.
    @available(iOS 16.0, macOS 13.0, tvOS 16.0, watchOS 9.0, visionOS 1.0, *)
    public let topResults: MusicItemCollection<MusicCatalogSearchResponse.TopResult>

```

MusicItem protocol을 따르는 MusicItemType들만 포함 가능

```swift
public struct MusicItemCollection<MusicItemType> where MusicItemType : MusicItem {
//...
//...
}
```
### Suggestions과 Top Results

Suggestion은 검색어 제안, 터치 시 해당 검색어를 입력한 검색 결과 return
Top Results는 현재까지 검색어를 기준으로 가장 많이 찾은 결과(곡, 플레이리스트, 아티스트) return

<img src="https://github.com/user-attachments/assets/14ce01d6-782a-42fe-a69f-2281ddec1f23" width="300">


TopResults는 enum의 연관값을 통해 가져오게 됨. 가져오려면 if case let 등 연관값 가져오는 방식을 이용해야함.

### TopResult

```swift
public enum TopResult : MusicItem, Equatable, Hashable, Identifiable, Sendable {

    case album(Album)

    case artist(Artist)

    case curator(Curator)

    case musicVideo(MusicVideo)

    case playlist(Playlist)

    case radioShow(RadioShow)

    case recordLabel(RecordLabel)

    case song(Song)

    case station(Station)

    public var id: MusicItemID { get }

    public var artwork: Artwork? { get }

    public var title: String { get }

    public static func == (a: MusicCatalogSearchResponse.TopResult, b: MusicCatalogSearchResponse.TopResult) -> Bool

    public func hash(into hasher: inout Hasher)

    @available(iOS 16.0, tvOS 16.0, watchOS 9.0, visionOS 1.0, macOS 13.0, *)
    public typealias ID = MusicItemID

    public var hashValue: Int { get }
}
```

### TopResult 값 가져오는 예시(Song)

```swift

let music = result.topResults.compactMap { topResult -> ASEntity.Music? in
    if case .song(let song) = topResult {
        return ASEntity.Music(
            id: song.id.rawValue,
            title: song.title,
            artist: song.artistName,
            artworkUrl: song.artwork?.url(width: 300, height: 300),
            previewUrl: song.previewAssets?.first?.url,
            artworkBackgroundColor: song.artwork?.backgroundColor?.toHex()
        )
    }
    return nil
}
```

## 재생

> MusicPlayer의 Queue에 삽입하여 순차대로 실행

PlaybackStatus



> [https://api.music.apple.com/v1/catalog/playlists/pl.2b0e6e332fdf4](https://api.music.apple.com/v1/catalog/us/playlists/pl.2b0e6e332fdf4)