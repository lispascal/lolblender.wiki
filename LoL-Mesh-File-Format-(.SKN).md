There are 3 known versions of the .SKN format. Versions 1, 2, and 4

Version 1 is the simplest. It has a header, a materials block, a meta-data block, an Indices data block, and a Vertices data block. Version 2 and 4 are similar, but have some extra data, the purpose of which is mostly unknown.

# Format (Versions 1, 2, and 4)
Field | Type | Size (bytes) | Condition | Description
------|------|--------------|-----------|-------------
header | SKN File Header  | 8	  | 
numMaterials | int	 | 4  | if header.matHeadersExist > 0 | number of Material Header blocks
MaterialHeaders * \[numMaterials\] | Material Header Data | 80*numMaterials | if header.matHeadersExist > 0 |
metaData | Meta-Data block | 12-60 |  | Contains numIndices & numVertices
indices | Index Data\[numIndices\]  | 4 * numIndices	  | |
vertices | Vertex Data\[numVertices\]  | 52 * numVertices | | 
endTab | int[3] | 12 | version >= 2 | Unknown data


## SKN File Header (Versions 1, 2, and 4)
Field | Type | Size (bytes) | Description
------|------|--------------|-------------
magic | int  | 4	    | 
version | short | 2			| 
matHeadersExist | short | 2 		| 1 if material headers exist, 0 otherwise
 |  | 8 		| total

### Material Headers (Versions 1, 2, and 4) 
Field | Type | Size (bytes) | Description
------|------|--------------|-------------
name | char[64] | 64	    | name of the material
startVertex | int | 4			| Start vertex of material. With 1 mat, should be 0
numVertices | int | 4			| Number of vertices for this material.
startIndex | int | 4			| Start index of material. With 1 mat, should be 0
numIndices | int | 4			| Number of indices for this material. Is equal to 3*number of triangles (faces)
           |     | 80                   | total


## Meta-Data block (Versions 1, 2, and 4)
Field | Type | Size (bytes) | Description
------|------|--------------|-------------
unknown(v4) | int | 4  | Version 4 only. Should be zero.
numIndices  | int | 4  | number of Indices in the file
numVertices | int | 4  | number of vertices in the file
MetaData(v4)| ?   | 48 | Version 4 only. unknown meta data. First byte is 52 (0x34, size of vertex structure), bytes 2-8 are 0. Some part of bytes 25-32 contain health bar vertical alignment (or something that affects it, like model size), probably as a float.
            |     | 12, 60(v4) | total

## Single Index Data (Versions 1, 2, and 4)
Sets of three of these give the data for one face, or triangle.
Field | Type | Size (bytes) | Description
------|------|--------------|-------------
buffer 		| short | 2  | unused
Index  		| short | 2  |
			| 		| 4  | total


## Single Vertex Data (Versions 1, 2, and 4)
Field | Type | Size (bytes) | Description
------|------|--------------|-------------
position                | float[3] | 12  | Position of vertex (x, y, z)
bone Indices  		| byte[4]  |  4  | Bones that affect this vertex
bone weights 		| float[4] | 16  | Amount that the bones above affect this vertex
normal vector 		| float[3] | 12  | Normal vector of this vertex
texture coordinates     | float[2] |  8  | This vertex's UV texture coordinates
                        |          | 52  | total

