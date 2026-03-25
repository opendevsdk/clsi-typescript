# Reference
## Compile
<details><summary><code>client.compile.<a href="/src/api/resources/compile/client/Client.ts">compileProject</a>(projectId, { ...params }) -> ClsiSDK.CompileResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Compile a project and return generated output metadata.

CLSI persists the project workspace between requests. The request body
must be wrapped in a top-level `compile` object.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.compile.compileProject("projectId", {
    compile: {}
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**projectId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `ClsiSDK.CompileRequestEnvelope` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CompileClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compile.<a href="/src/api/resources/compile/client/Client.ts">stopProjectCompile</a>(projectId) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stop an active compile for the project if one is running.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.compile.stopProjectCompile("projectId");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**projectId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CompileClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compile.<a href="/src/api/resources/compile/client/Client.ts">clearProjectCache</a>(projectId) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stop any active compile and remove persisted project state.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.compile.clearProjectCache("projectId");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**projectId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CompileClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compile.<a href="/src/api/resources/compile/client/Client.ts">compileProjectForUser</a>(projectId, userId, { ...params }) -> ClsiSDK.CompileResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Compile a project in a user-isolated workspace.

The upstream service expects `userId` to be a 24-character hex string.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.compile.compileProjectForUser("projectId", "userId", {
    compile: {}
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**projectId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `ClsiSDK.CompileRequestEnvelope` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CompileClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compile.<a href="/src/api/resources/compile/client/Client.ts">stopProjectCompileForUser</a>(projectId, userId) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stop an active user-scoped compile.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.compile.stopProjectCompileForUser("projectId", "userId");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**projectId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CompileClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compile.<a href="/src/api/resources/compile/client/Client.ts">clearProjectCacheForUser</a>(projectId, userId) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Remove user-scoped persisted compile state for a project.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.compile.clearProjectCacheForUser("projectId", "userId");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**projectId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CompileClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Outputs
<details><summary><code>client.outputs.<a href="/src/api/resources/outputs/client/Client.ts">downloadOutputArchive</a>(projectId, buildId) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Download all generated output files for a build as `output.zip`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.outputs.downloadOutputArchive("projectId", "buildId");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**projectId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**buildId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OutputsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.outputs.<a href="/src/api/resources/outputs/client/Client.ts">downloadOutputArchiveForUser</a>(projectId, userId, buildId) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Download all generated output files for a user-scoped build as `output.zip`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.outputs.downloadOutputArchiveForUser("projectId", "userId", "buildId");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**projectId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**buildId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OutputsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Service
<details><summary><code>client.service.<a href="/src/api/resources/service/client/Client.ts">getProjectStatus</a>(projectId) -> string</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lightweight project status probe that returns plain `OK`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.service.getProjectStatus("projectId");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**projectId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ServiceClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.service.<a href="/src/api/resources/service/client/Client.ts">postProjectStatus</a>(projectId) -> string</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

POST variant of the project status probe.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.service.postProjectStatus("projectId");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**projectId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ServiceClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.service.<a href="/src/api/resources/service/client/Client.ts">getServiceStatus</a>() -> string</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Service liveness probe that returns `CLSI is alive`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.service.getServiceStatus();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `ServiceClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.service.<a href="/src/api/resources/service/client/Client.ts">healthCheck</a>() -> ClsiSDK.HealthCheckResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Operational health probe.

On success the service returns plain text `OK`. When the process is too
old or disk is critically low, it returns a JSON object describing the
condition instead.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.service.healthCheck();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `ServiceClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.service.<a href="/src/api/resources/service/client/Client.ts">runSmokeTest</a>() -> string</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Force a smoke test compile and return plain text `OK` on success.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.service.runSmokeTest();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `ServiceClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Sync
<details><summary><code>client.sync.<a href="/src/api/resources/sync/client/Client.ts">syncFromCode</a>(projectId, { ...params }) -> ClsiSDK.SyncFromCodeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Map a source file position to one or more PDF positions using SyncTeX.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.sync.syncFromCode("projectId", {
    file: "file",
    line: 1,
    column: 1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**projectId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `ClsiSDK.SyncFromCodeRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sync.<a href="/src/api/resources/sync/client/Client.ts">syncFromPdf</a>(projectId, { ...params }) -> ClsiSDK.SyncFromPdfResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Map a PDF position back to source code positions using SyncTeX.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.sync.syncFromPdf("projectId", {
    page: 1,
    h: 1.1,
    v: 1.1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**projectId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `ClsiSDK.SyncFromPdfRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sync.<a href="/src/api/resources/sync/client/Client.ts">syncFromCodeForUser</a>(projectId, userId, { ...params }) -> ClsiSDK.SyncFromCodeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Map a source file position to PDF positions in a user-isolated workspace.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.sync.syncFromCodeForUser("projectId", "userId", {
    file: "file",
    line: 1,
    column: 1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**projectId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `ClsiSDK.SyncFromCodeForUserRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sync.<a href="/src/api/resources/sync/client/Client.ts">syncFromPdfForUser</a>(projectId, userId, { ...params }) -> ClsiSDK.SyncFromPdfResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Map a PDF position back to source code in a user-isolated workspace.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.sync.syncFromPdfForUser("projectId", "userId", {
    page: 1,
    h: 1.1,
    v: 1.1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**projectId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `ClsiSDK.SyncFromPdfForUserRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Wordcount
<details><summary><code>client.wordcount.<a href="/src/api/resources/wordcount/client/Client.ts">wordcount</a>(projectId, { ...params }) -> ClsiSDK.WordcountResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Run `texcount` for a file in the project workspace.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.wordcount.wordcount("projectId");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**projectId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `ClsiSDK.WordcountRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `WordcountClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.wordcount.<a href="/src/api/resources/wordcount/client/Client.ts">wordcountForUser</a>(projectId, userId, { ...params }) -> ClsiSDK.WordcountResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Run `texcount` in a user-isolated workspace.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.wordcount.wordcountForUser("projectId", "userId");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**projectId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `ClsiSDK.WordcountForUserRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `WordcountClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

