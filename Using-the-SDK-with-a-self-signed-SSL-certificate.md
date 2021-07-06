```swift
import Foundation
import ElementsSDK

class CustomURLSessionRequestBuilder<T>: URLSessionRequestBuilder<T> {
    required init(method: String, URLString: String, parameters: [String : Any]?, headers: [String : String] = [:]) {
        super.init(method: method, URLString: URLString, parameters: parameters, headers: headers)
        self.taskDidReceiveChallenge = { _, _, c in (.useCredential, URLCredential(trust: c.protectionSpace.serverTrust!)) }
    }
}

class CustomURLSessionDecodableRequestBuilder<T: Decodable>: URLSessionDecodableRequestBuilder<T> {
    required init(method: String, URLString: String, parameters: [String : Any]?, headers: [String : String] = [:]) {
        super.init(method: method, URLString: URLString, parameters: parameters, headers: headers)
        self.taskDidReceiveChallenge = { _, _, c in (.useCredential, URLCredential(trust: c.protectionSpace.serverTrust!)) }
    }
}


class CustomURLSessionRequestBuilderFactory: RequestBuilderFactory {
    func getNonDecodableBuilder<T>() -> RequestBuilder<T>.Type {
        return CustomURLSessionRequestBuilder<T>.self
    }

    func getBuilder<T: Decodable>() -> RequestBuilder<T>.Type {
        return CustomURLSessionDecodableRequestBuilder<T>.self
    }
}


ElementsSDKAPI.basePath = ...
ElementsSDKAPI.requestBuilderFactory = CustomURLSessionRequestBuilderFactory()
ElementsSDKAPI.customHeaders = ["Authorization": "Bearer \(...)"]
```