TPC-H benchmark mit --output bench_first.json und dann compare_benchmarks
Between scans bei TPC-H #6
Messung Single-threaded

Die Information, dass Chunks sortiert werden, werden nicht weitergereicht. Daher werden between scans nur am Anfang angewandt

Bei Scans werden PosLists erstellt, die jeweils genau einen Chunk referenzieren, FALLS die PosList-Flag references_single_chunk gesetzt ist

Macht es auf einem ReferenceSegment Sinn, sortiert zu suchen?

Welche Operatoren könnten überhaupt sinnvoll die Flags setzen und erhalten? Wo können wir es nicht wissen (SIMD)? 
*  Timeout 30min z.B. HashJoin