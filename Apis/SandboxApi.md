# SandboxApi

All URIs are relative to *http://localhost:8080*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [[**1**|SandboxApi]] | **GET** /v1/sandbox | GETエンドポイント |
| [**2**](SandboxApi.md#2) | **GET** /v1/sandbox/param | GETエンドポイント |
| [**3**](SandboxApi.md#3) | **POST** /v1/sandbox | POSTエンドポイント |

[[**1**|SandboxApi]] 
<a name="1"></a>
# **1**
> SandBoxResponse 1()

GETエンドポイント

    デフォルトのGETエンドポイント

### Parameters
This endpoint does not need any parameter.

### Return type

[**SandBoxResponse**](../Models/SandBoxResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

<a name="2"></a>
# **2**
> SandBoxResponse 2(param)

GETエンドポイント

    パラメーター付きGETエンドポイント

### Parameters

|Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **param** | **String**|  | [default to null] |

### Return type

[**SandBoxResponse**](../Models/SandBoxResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

<a name="3"></a>
# **3**
> SandBoxResponse 3(SandBoxRequest)

POSTエンドポイント

    POSTエンドポイント

### Parameters

|Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **SandBoxRequest** | [**SandBoxRequest**](../Models/SandBoxRequest.md)| 文字のパラメータ | |

### Return type

[**SandBoxResponse**](../Models/SandBoxResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

