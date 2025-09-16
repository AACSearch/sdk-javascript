# AACSearch JavaScript/TypeScript SDK

The official JavaScript/TypeScript SDK for AACSearch - The intelligent search platform for developers.

## 🚀 Features

- **Type-Safe**: Full TypeScript support with comprehensive type definitions
- **Modern**: Built for ES2020+ with async/await support
- **Lightweight**: Minimal dependencies and optimized bundle size
- **Universal**: Works in browsers, Node.js, and edge environments
- **Developer-Friendly**: Intuitive API with excellent IntelliSense support

## 📦 Installation

```bash
npm install @aacsearch/sdk
# or
yarn add @aacsearch/sdk
# or
pnpm add @aacsearch/sdk
```

## 🛠 Quick Start

```typescript
import { AACSearch } from '@aacsearch/sdk';

// Initialize the client
const client = new AACSearch({
  apiKey: 'your-api-key',
  organizationId: 'your-org-id'
});

// Perform a search
const results = await client.search({
  query: 'machine learning',
  filters: {
    category: 'tech',
    language: 'en'
  }
});

console.log(results);
```

## 📖 API Reference

### Client Configuration

```typescript
const client = new AACSearch({
  apiKey: string;           // Required: Your AACSearch API key
  organizationId?: string;  // Optional: Organization ID for multi-tenant setups
  baseUrl?: string;         // Optional: Custom API base URL
  timeout?: number;         // Optional: Request timeout in milliseconds
});
```

### Search Methods

#### Basic Search
```typescript
const results = await client.search({
  query: string;                    // Search query
  limit?: number;                   // Max results (default: 20)
  offset?: number;                  // Pagination offset
  filters?: SearchFilters;          // Advanced filters
  sort?: 'relevance' | 'date';      // Sort order
});
```

#### Semantic Search
```typescript
const results = await client.semanticSearch({
  query: string;
  threshold?: number;               // Similarity threshold (0-1)
  includeMetadata?: boolean;        // Include result metadata
});
```

#### AI-Powered Chat Search
```typescript
const response = await client.chatSearch({
  message: string;                  // User question/query
  context?: string[];               // Previous conversation context
  stream?: boolean;                 // Enable streaming responses
});
```

### Index Management

```typescript
// Create index
await client.createIndex({
  name: string;
  schema: IndexSchema;
});

// Add documents
await client.addDocuments('index-name', documents);

// Update document
await client.updateDocument('index-name', 'doc-id', document);

// Delete document
await client.deleteDocument('index-name', 'doc-id');
```

## 🔧 Advanced Usage

### Custom Headers & Authentication

```typescript
const client = new AACSearch({
  apiKey: 'your-api-key',
  headers: {
    'X-Custom-Header': 'value'
  }
});
```

### Error Handling

```typescript
try {
  const results = await client.search({ query: 'test' });
} catch (error) {
  if (error instanceof AACSearchError) {
    console.error('AACSearch Error:', error.message, error.code);
  } else {
    console.error('Unexpected error:', error);
  }
}
```

### TypeScript Types

```typescript
import type { 
  SearchResult,
  SearchFilters,
  IndexSchema,
  Document
} from '@aacsearch/sdk';
```

## 🌐 Browser Usage

```html
<!-- Via CDN -->
<script src="https://unpkg.com/@aacsearch/sdk/dist/aacsearch.umd.js"></script>
<script>
  const client = new AACSearch.default({
    apiKey: 'your-api-key'
  });
</script>
```

## 🔗 Links

- [📚 Documentation](https://docs.aacsearch.com/sdk/javascript)
- [🌐 AACSearch Platform](https://aacsearch.com)
- [🐛 Issues](https://github.com/AACSearch/sdk-javascript/issues)
- [📋 Changelog](https://github.com/AACSearch/sdk-javascript/releases)

## 📄 License

MIT © [AACSearch](https://github.com/AACSearch)