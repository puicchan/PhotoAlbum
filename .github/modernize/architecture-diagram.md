# Architecture Diagram

PhotoAlbum is an ASP.NET Core 9.0 Razor Pages web application for photo gallery management, using SQL Server LocalDB for metadata storage and local file system for image storage.

## Application Architecture

```mermaid
flowchart TD
    Browser["Browser\nUser Interface"]

    subgraph WebApp["ASP.NET Core 9.0 Web Application"]
        subgraph Pages["Razor Pages - Presentation Layer"]
            IndexPage["Index.cshtml\nGallery Grid + Upload"]
            DetailPage["Detail.cshtml\nFull-size Photo + Metadata"]
            PhotoFilePage["PhotoFile.cshtml\nFile Retrieval Endpoint"]
        end

        subgraph Services["Service Layer"]
            PhotoService["PhotoService\nUpload, Retrieve, Delete\nValidation, Image Processing"]
            IPhotoService["IPhotoService\nInterface"]
        end

        subgraph Data["Data Access Layer"]
            DbContext["PhotoAlbumContext\nEF Core DbContext"]
            Migrations["EF Core Migrations\nAuto-applied on startup"]
        end
    end

    subgraph Storage["Storage"]
        SQLServer["SQL Server LocalDB\nPhotoAlbumDb\nPhoto Metadata"]
        LocalFS["Local File System\nwwwroot/uploads\nImage Files"]
    end

    subgraph Libraries["Key Libraries"]
        EFCore["EF Core 9.0\nSQL Server Provider"]
        ImageSharp["SixLabors.ImageSharp 3.x\nImage Dimension Extraction"]
    end

    Browser -->|"HTTP Requests"| Pages
    Pages -->|"Calls"| IPhotoService
    IPhotoService -->|"Implemented by"| PhotoService
    PhotoService -->|"CRUD via EF Core"| DbContext
    PhotoService -->|"Read dimensions"| ImageSharp
    PhotoService -->|"Store image files"| LocalFS
    DbContext -->|"SQL queries"| SQLServer
    DbContext --> EFCore
    Migrations -->|"Schema updates"| SQLServer
```
