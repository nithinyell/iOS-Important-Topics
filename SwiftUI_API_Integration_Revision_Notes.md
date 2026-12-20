# SwiftUI API Integration – Complete Revision Notes

**Date:** December 19, 2026  
**Topics:** Swift, SwiftUI, MVVM, Repository Pattern, Dependency Injection, Concurrency, Swift Testing

---

## 1. Architecture overview

Build an Albums application that fetches the Apple Music Most Played Albums API.

**API**

```text
https://rss.marketingtools.apple.com/api/v2/us/music/most-played/50/albums.json
```

### Architecture

```text
ContentView (SwiftUI)
       |
       v
AlbumsViewModel
       |
       v
AlbumsRepository (Protocol)
       |
       v
DefaultAlbumRepository
       |
       v
NetworkManager (Protocol)
       |
       v
URLSession
```

### Responsibilities

| Layer | Responsibility |
|---|---|
| View | Displays UI |
| ViewModel | Manages UI state and presentation logic |
| Repository | Fetches and decodes application data |
| NetworkManager | Handles HTTP requests |
| Model | Represents API response data |

**Benefits:** separation of concerns, loose coupling, testability, easier maintenance, and independent implementation changes.

---

## 2. Models

```swift
struct FeedResponse: Decodable {
    let feed: Feed
}

struct Feed: Decodable {
    let results: [Album]
}

struct Album: Decodable, Identifiable, Hashable {
    let id: String
    let name: String
    let artistName: String
    let artworkUrl100: String
}
```

### Important concepts

- **Decodable:** Converts JSON into Swift model objects.
- **Identifiable:** Provides a stable identity for SwiftUI collections.
- **Hashable:** Allows instances to be compared and used in hash-based collections.

Because `Album` conforms to `Identifiable`, SwiftUI can identify rows using:

```swift
List(albums) { album in
    Text(album.name)
}
```

Alternatively, provide an explicit identifier:

```swift
List(albums, id: \.id) { album in
    Text(album.name)
}
```

---

## 3. Network layer

### Network protocol

```swift
protocol NetworkManager: Sendable {
    func fetchData(url: String) async throws -> Data
}
```

**Why use a protocol?**

- Abstraction.
- Dependency injection.
- Easier mocking.
- Independent implementations.

### Network errors

```swift
enum NetworkError: Error {
    case badUrl
    case invalidResponse
    case httpError(Int)
}
```

### Network implementation

```swift
struct Network: NetworkManager {

    func fetchData(url: String) async throws -> Data {

        guard let url = URL(string: url) else {
            throw NetworkError.badUrl
        }

        let request = URLRequest(url: url)

        let (data, response) =
            try await URLSession.shared.data(for: request)

        guard let httpResponse = response as? HTTPURLResponse else {
            throw NetworkError.invalidResponse
        }

        guard 200..<300 ~= httpResponse.statusCode else {
            throw NetworkError.httpError(httpResponse.statusCode)
        }

        return data
    }
}
```

### Important concepts

- **`async`:** Marks a function as asynchronous.
- **`await`:** Suspends execution until an asynchronous operation completes.
- **`throws`:** Allows a function to propagate errors.
- **`URLSession.shared.data(for:)`:** Performs an asynchronous request and returns `(Data, URLResponse)`.

A successful network connection does not necessarily mean the server returned a successful HTTP response. Validate the HTTP status code.

Common HTTP status codes:

| Code | Meaning |
|---|---|
| 200 | OK |
| 400 | Bad Request |
| 401 | Unauthorized |
| 404 | Not Found |
| 500 | Internal Server Error |

**Error-handling principle:** Avoid catching every error and converting it to `.unknown`. Doing so loses useful information, including connectivity and cancellation errors. Let original errors propagate unless there is a specific reason to translate them.

---

## 4. Repository pattern

### Repository protocol

```swift
protocol AlbumsRepository: Sendable {
    func fetchAlbums() async throws -> [Album]
}
```

### Default implementation

```swift
struct DefaultAlbumRepository: AlbumsRepository {

    private let network: any NetworkManager

    private let endpoint =
        "https://rss.marketingtools.apple.com/api/v2/us/music/most-played/50/albums.json"

    init(network: any NetworkManager) {
        self.network = network
    }

    func fetchAlbums() async throws -> [Album] {

        let data = try await network.fetchData(url: endpoint)

        let response = try JSONDecoder().decode(
            FeedResponse.self,
            from: data
        )

        return response.feed.results
    }
}
```

### Why use Repository Pattern?

The repository separates data retrieval from presentation logic.

The ViewModel does not need to know about:

- API endpoints.
- URLSession.
- JSONDecoder.
- HTTP response handling.
- Where the data comes from.

It only asks the repository for albums.

**Where should JSON decoding happen?** In this architecture, decoding belongs to the repository because it converts raw network data into application models.

---

## 5. ViewModel – MVVM

### UI state

```swift
enum ViewState {
    case loading
    case loaded([Album])
    case error(String)
}
```

An enum represents mutually exclusive UI states. The screen can be loading, loaded, or in an error state. This is clearer than maintaining multiple independent Boolean properties.

### AlbumsViewModel

```swift
import Observation

@Observable
@MainActor
final class AlbumsViewModel {

    private(set) var state: ViewState = .loading

    private let repository: any AlbumsRepository

    init(repository: any AlbumsRepository) {
        self.repository = repository
    }

    func loadAlbums() async {

        do {
            let albums = try await repository.fetchAlbums()

            try Task.checkCancellation()

            state = .loaded(albums)

        } catch is CancellationError {
            return

        } catch {
            state = .error(error.localizedDescription)
        }
    }
}
```

### Important concepts

- **`@Observable`:** Makes the class observable using Apple's Observation framework. SwiftUI can automatically track properties read by a view.
- **`@MainActor`:** Isolates ViewModel operations to the main actor. This is important for UI-related state.
- **`private(set)`:** External code can read the property, but only the ViewModel can modify it.
- **`private let`:** Makes the dependency private and immutable.
- **`Task.checkCancellation()`:** Checks whether the current task has been cancelled.

UI-related state should be managed through the main actor to avoid unsafe concurrent access.

---

## 6. SwiftUI view

```swift
import SwiftUI

struct ContentView: View {

    @State private var viewModel: AlbumsViewModel

    init(viewModel: AlbumsViewModel) {
        _viewModel = State(initialValue: viewModel)
    }

    var body: some View {

        Group {

            switch viewModel.state {

            case .loading:
                ProgressView("Loading Albums...")

            case .loaded(let albums):

                List(albums) { album in
                    albumRow(album: album)
                }
                .navigationTitle("Albums")
                .listStyle(.plain)

            case .error(let message):

                Text(message)
                    .foregroundStyle(.red)
            }
        }
        .task {
            await viewModel.loadAlbums()
        }
    }

    @ViewBuilder
    private func albumRow(album: Album) -> some View {

        HStack {

            AsyncImage(
                url: URL(string: album.artworkUrl100)
            ) { phase in

                switch phase {

                case .empty:
                    ProgressView()

                case .success(let image):
                    image
                        .resizable()
                        .scaledToFill()

                case .failure:
                    Image(systemName: "music.note")
                        .resizable()
                        .scaledToFit()
                        .padding(12)

                @unknown default:
                    EmptyView()
                }
            }
            .frame(width: 50, height: 50)
            .clipShape(RoundedRectangle(cornerRadius: 8))

            VStack(alignment: .leading) {

                Text(album.name)
                    .font(.headline)

                Text(album.artistName)
                    .font(.subheadline)
            }
        }
    }
}
```

### Why use `@State` with `@Observable`?

When a View owns an `@Observable` model, `@State` maintains its identity across SwiftUI view updates.

If the parent owns the ViewModel, use an ownership approach appropriate to that parent instead.

### Why use `.task`?

`.task` runs asynchronous work associated with the view lifecycle. SwiftUI can cancel the task when the view disappears.

### Why use `@ViewBuilder`?

It allows a function to return different view structures through conditional branches.

### Why use `AsyncImage`?

It provides asynchronous remote image loading without implementing a custom image-loading system.

---

## 7. Dependency injection

Dependency Injection means providing an object's dependencies from outside instead of creating them internally.

### Without Dependency Injection

```swift
class AlbumsViewModel {

    let repository = DefaultAlbumRepository(
        network: Network()
    )
}
```

Problems:

- Tightly coupled.
- Difficult to replace dependencies.
- Difficult to unit test.

### With Dependency Injection

```swift
@MainActor
func makeAlbumsViewModel() -> AlbumsViewModel {

    let network = Network()

    let repository = DefaultAlbumRepository(
        network: network
    )

    return AlbumsViewModel(
        repository: repository
    )
}
```

Usage:

```swift
ContentView(
    viewModel: makeAlbumsViewModel()
)
```

Benefits: loose coupling, easier testing, better flexibility, and support for different implementations.

---

## 8. Swift Testing

Swift Testing is Apple's modern testing framework.

```swift
import Testing
```

### XCTest vs Swift Testing

| XCTest | Swift Testing |
|---|---|
| `XCTestCase` | `@Suite` |
| Test method convention | `@Test` |
| `XCTAssertEqual` | `#expect(a == b)` |
| `XCTAssertTrue` | `#expect(condition)` |
| `XCTFail` | `Issue.record` |
| `XCTUnwrap` | `try #require(...)` |

---

## 9. Mock repository

Unit tests should not make actual API requests. Instead, create a mock repository that returns controlled results.

```swift
enum MockError: Error {
    case sampleError
}

struct MockAlbumRepository: AlbumsRepository {

    private let result: Result<[Album], Error>

    init(result: Result<[Album], Error>) {
        self.result = result
    }

    func fetchAlbums() async throws -> [Album] {
        try result.get()
    }
}
```

### How does it work?

Success:

```swift
MockAlbumRepository(
    result: .success(expectedAlbums)
)
```

Failure:

```swift
MockAlbumRepository(
    result: .failure(MockError.sampleError)
)
```

`Result.get()` returns the success value or throws the failure.

This lets us test both scenarios without calling the real API.

---

## 10. Complete Swift Testing implementation

```swift
import Testing
@testable import YourApp

enum MockError: Error {
    case sampleError
}

struct MockAlbumRepository: AlbumsRepository {

    private let result: Result<[Album], Error>

    init(result: Result<[Album], Error>) {
        self.result = result
    }

    func fetchAlbums() async throws -> [Album] {
        try result.get()
    }
}

@Suite("Albums ViewModel Tests")
@MainActor
struct AlbumsViewModelTests {

    @Test("Initial state should be loading")
    func testInitialState() {

        let repository = MockAlbumRepository(
            result: .success([])
        )

        let viewModel = AlbumsViewModel(
            repository: repository
        )

        if case .loading = viewModel.state {
            #expect(true)
        } else {
            Issue.record("Expected loading state")
        }
    }

    @Test("Successfully loads albums")
    func testLoadAlbumsSuccess() async {

        // Arrange
        let expectedAlbums = [
            Album(
                id: "1234",
                name: "Sample",
                artistName: "Artist",
                artworkUrl100: "artist URL"
            )
        ]

        let repository = MockAlbumRepository(
            result: .success(expectedAlbums)
        )

        let viewModel = AlbumsViewModel(
            repository: repository
        )

        // Act
        await viewModel.loadAlbums()

        // Assert
        guard case .loaded(let albums) = viewModel.state else {
            Issue.record("Expected loaded state")
            return
        }

        #expect(albums == expectedAlbums)
        #expect(albums.count == 1)
        #expect(albums.first?.name == "Sample")
    }

    @Test("Handles repository failure")
    func testLoadAlbumsFailure() async {

        // Arrange
        let repository = MockAlbumRepository(
            result: .failure(MockError.sampleError)
        )

        let viewModel = AlbumsViewModel(
            repository: repository
        )

        // Act
        await viewModel.loadAlbums()

        // Assert
        guard case .error(let message) = viewModel.state else {
            Issue.record("Expected error state")
            return
        }

        #expect(!message.isEmpty)
    }
}
```

Replace `YourApp` with your actual application module name.

---

## 11. AAA testing pattern

Every unit test should follow AAA.

### Arrange

Prepare the test environment.

```swift
let repository = MockAlbumRepository(
    result: .success(expectedAlbums)
)

let viewModel = AlbumsViewModel(
    repository: repository
)
```

### Act

Execute the method being tested.

```swift
await viewModel.loadAlbums()
```

### Assert

Verify the expected output.

```swift
guard case .loaded(let albums) = viewModel.state else {
    Issue.record("Expected loaded state")
    return
}

#expect(albums == expectedAlbums)
```

**AAA = Arrange, Act, Assert.**

---

## 12. Mock, Stub, Spy and Fake

These terms are important for interviews.

| Type | Purpose |
|---|---|
| Dummy | Object passed around but not actually used |
| Stub | Returns predefined responses |
| Mock | Verifies expected interactions |
| Spy | Records interactions for later verification |
| Fake | Working simplified implementation |

Our `MockAlbumRepository` is technically a stub because it returns predefined results.

### Implementing a Spy

To verify how many times `fetchAlbums()` is called, introduce a spy.

```swift
actor AlbumRepositorySpy: AlbumsRepository {

    private(set) var fetchAlbumsCallCount = 0

    private let result: Result<[Album], Error>

    init(result: Result<[Album], Error>) {
        self.result = result
    }

    func fetchAlbums() async throws -> [Album] {

        fetchAlbumsCallCount += 1

        return try result.get()
    }

    func callCount() -> Int {
        fetchAlbumsCallCount
    }
}
```

Test:

```swift
@Test("Repository should be called exactly once")
@MainActor
func testRepositoryCallCount() async {

    let repository = AlbumRepositorySpy(
        result: .success([])
    )

    let viewModel = AlbumsViewModel(
        repository: repository
    )

    await viewModel.loadAlbums()

    let count = await repository.callCount()

    #expect(count == 1)
}
```

The spy uses actor isolation to protect its mutable call count and make it safe to use across concurrency boundaries.

---

## 13. Important interview questions

### Q1. Why use MVVM?

MVVM separates UI presentation from application logic. The View displays data, the ViewModel manages presentation state, and the Model represents application data.

### Q2. Why use Repository Pattern?

It abstracts the data source and separates data access from presentation logic.

### Q3. Why inject protocols instead of concrete implementations?

Protocols provide abstraction and allow dependencies to be replaced with mocks, stubs or alternative implementations.

### Q4. Why use async/await?

It provides readable asynchronous code without deeply nested completion handlers.

### Q5. What is `@MainActor`?

It isolates declarations to the main actor, making access to UI-related state safe from concurrent access.

### Q6. What is `@Observable`?

It enables property observation using Apple's Observation framework.

### Q7. Difference between `@StateObject` and `@State`?

`@StateObject` owns an `ObservableObject` reference and manages its lifecycle.

`@State` can own an `@Observable` reference and maintain its identity.

### Q8. What is `Sendable`?

Sendable identifies types that can safely cross concurrency boundaries.

### Q9. Why use `Task.checkCancellation()`?

It checks cancellation and throws `CancellationError` if the current task has been cancelled.

### Q10. What is Dependency Injection?

Providing dependencies externally instead of constructing them inside the dependent object.

### Q11. What is the difference between a mock and a stub?

A stub provides predefined responses. A mock verifies expected interactions.

### Q12. Why should JSON decoding not happen in the ViewModel?

Decoding is a data-layer responsibility. Keeping it in the repository improves separation of concerns.

---

## 14. Additional production improvements

Before considering this application production-ready, consider:

1. Add a retry mechanism.
2. Map technical errors to user-friendly messages.
3. Add network timeout configuration.
4. Handle empty album results.
5. Add pull-to-refresh.
6. Add pagination if the API supports it.
7. Add repository-level unit tests.
8. Add network-level tests using `URLProtocol`.
9. Add loading-state and cancellation tests.
10. Consider image caching for more advanced image-loading requirements.

---

## 15. Final revision checklist

- [ ] Understand MVVM architecture.
- [ ] Understand Repository Pattern.
- [ ] Understand Dependency Injection.
- [ ] Understand protocols and abstractions.
- [ ] Understand async/await.
- [ ] Understand throws and error propagation.
- [ ] Understand `@Observable`.
- [ ] Understand `@MainActor`.
- [ ] Understand `Sendable`.
- [ ] Understand SwiftUI `.task`.
- [ ] Understand `AsyncImage`.
- [ ] Understand Swift Testing.
- [ ] Understand `@Suite` and `@Test`.
- [ ] Understand `#expect` and `Issue.record`.
- [ ] Understand AAA testing.
- [ ] Understand Mock, Stub, Spy and Fake.
- [ ] Know how to test success and failure scenarios.

---

## Key takeaway

A good iOS implementation is not just about successfully fetching data. It is about separating responsibilities, managing concurrency correctly, handling failures, and making every important component independently testable.
