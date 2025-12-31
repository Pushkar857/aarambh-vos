# Aarambh OS - 3-Tier Architecture Documentation

## Overview

Aarambh OS implements a clean 3-tier architecture pattern for file management, separating concerns into distinct layers for maintainability, scalability, and testability.

## Architecture Layers

### 1. Data Access Layer (DAL)
**Location**: `src/services/data-access/`

**Purpose**: Handles all direct interactions with Supabase database

**Key Components**:
- `fileDataAccess.ts` - Database operations for file CRUD
  - `createFile()` - Insert new file records
  - `updateFile()` - Update existing files
  - `getFilesByType()` - Query files by type and extension
  - `getFileById()` - Retrieve single file
  - `deleteFile()` - Remove file records
  - `getCurrentUserId()` - Get authenticated user

**Responsibilities**:
- Database queries and mutations
- Error handling for database operations
- Type safety with TypeScript database types
- Authentication state management

### 2. Business Logic Layer (BLL)
**Location**: `src/services/business-logic/`

**Purpose**: Implements business rules, validation, and file operations logic

**Key Components**:
- `fileService.ts` - Core file management service
  - File extension mapping (`.rer` for Docs, `.exi` for Sheets, `.mvp` for Slides)
  - Preview generation
  - File validation
  - Save/load orchestration

**Key Features**:
- **Custom File Extensions**:
  - Documents → `.rer` extension
  - Spreadsheets → `.exi` extension
  - Presentations → `.mvp` extension

- **Preview Generation**:
  - Automatic preview data creation
  - Content summarization
  - Metadata extraction

- **Validation**:
  - File name validation (length, emptiness)
  - Content structure validation
  - User permission checks

**Responsibilities**:
- Business rules enforcement
- Data transformation and formatting
- Preview data generation
- File naming conventions
- Cross-layer orchestration

### 3. Presentation Layer
**Location**: `src/hooks/` and `src/components/aarambh-office/apps/`

**Purpose**: UI components and user interaction logic

**Key Components**:

#### Custom Hook: `useFileManager`
**Location**: `src/hooks/useFileManager.ts`

Provides React components with file management capabilities:
- State management for files and loading states
- File operations (save, load, delete, create new)
- User feedback through toasts
- Async operation handling

**API**:
```typescript
const {
  files,              // Array of saved files
  currentFileId,      // ID of currently open file
  isLoading,          // Loading state for operations
  isSaving,           // Saving state indicator
  loadFiles,          // Fetch all files
  saveFile,           // Save/update file
  loadFile,           // Load specific file
  deleteFile,         // Delete file
  createNewFile       // Reset to new file state
} = useFileManager({ fileType, onFileLoaded });
```

#### UI Components:
- `AarambhDocs.tsx` - Document editor using `.rer` format
- `AarambhSheets.tsx` - Spreadsheet using `.exi` format
- `AarambhSlides.tsx` - Presentation builder using `.mvp` format

**Responsibilities**:
- User interface rendering
- User input handling
- State management for UI
- Calling business logic layer
- Displaying feedback to users

## File Format Specifications

### Document Files (.rer)
```typescript
{
  content: {
    pages: string[],
    style: DocumentStyle
  },
  metadata: {
    pageCount: number,
    pageSize: 'A1' | 'A3' | 'A4' | 'A5'
  },
  preview_data: {
    summary: string,
    lastModified: string
  }
}
```

### Spreadsheet Files (.exi)
```typescript
{
  content: {
    sheets: Sheet[]
  },
  metadata: {
    sheetCount: number,
    cellCount: number
  },
  preview_data: {
    summary: string,
    lastModified: string
  }
}
```

### Presentation Files (.mvp)
```typescript
{
  content: {
    slides: Slide[]
  },
  metadata: {
    slideCount: number
  },
  preview_data: {
    summary: string,
    lastModified: string
  }
}
```

## Data Flow

### Saving a File
```
User Action (UI)
  ↓
useFileManager.saveFile()
  ↓
FileService.saveFile()
  ├→ validateFileName()
  ├→ generatePreview()
  └→ FileDataAccess.createFile() / updateFile()
       ↓
    Supabase Database
```

### Loading Files
```
Component Mount
  ↓
useFileManager.loadFiles()
  ↓
FileService.loadFiles()
  ↓
FileDataAccess.getFilesByType()
  ↓
Supabase Database
  ↓
Return files to component
```

## Key Features

### 1. Preview Support
All files automatically generate preview data:
- Thumbnail/summary text
- Last modified timestamp
- Metadata snapshot

### 2. Rename Capability
Users can rename files during save operations:
- Validation prevents empty names
- Length limits enforced (200 characters)
- Automatic extension appending

### 3. File Type Isolation
Each file type has its own extension and storage:
- Type-safe operations
- Easy filtering by extension
- Clear file identification

### 4. Error Handling
Comprehensive error handling at each layer:
- Database errors caught at DAL
- Business logic validation at BLL
- User-friendly messages at presentation layer

## Benefits of This Architecture

1. **Separation of Concerns**: Each layer has a single responsibility
2. **Testability**: Layers can be tested independently
3. **Maintainability**: Changes in one layer don't affect others
4. **Scalability**: Easy to add new file types or features
5. **Reusability**: Services can be used across different components
6. **Type Safety**: Full TypeScript support throughout

## Adding New File Types

To add a new file type:

1. **Update Business Logic Layer**:
```typescript
// In fileService.ts
private static readonly FILE_EXTENSION_MAP = {
  doc: ".rer",
  sheet: ".exi",
  slide: ".mvp",
  newType: ".ext"  // Add new mapping
};
```

2. **Create UI Component**:
```typescript
const { files, saveFile, loadFile } = useFileManager({
  fileType: "newType",
  onFileLoaded: (file) => {
    // Handle loaded file
  }
});
```

3. **No DAL changes needed** - automatically supported

## Database Schema

Files are stored in `aarambh_documents` table:
- `id` - UUID primary key
- `user_id` - Foreign key to user
- `title` - File name
- `file_type` - Type identifier (doc/sheet/slide)
- `file_extension` - Extension (.rer/.exi/.mvp)
- `content` - JSONB file content
- `metadata` - JSONB additional data
- `preview_data` - JSONB preview information
- `created_at` - Timestamp
- `updated_at` - Timestamp

## Security

- Row Level Security (RLS) enabled on `aarambh_documents`
- Users can only access their own files
- Authentication required for all operations
- Validation at multiple layers

## Performance Considerations

- Files indexed by `user_id`, `file_type`, and `file_extension`
- Efficient queries with proper filtering
- Preview data stored for quick loading
- Async operations for non-blocking UI

---

**Last Updated**: November 2025
**Architecture Version**: 1.0
