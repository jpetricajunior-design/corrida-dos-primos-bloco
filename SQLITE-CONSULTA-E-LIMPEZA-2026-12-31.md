# Corrida em Blocos — SQLite de consulta e limpeza de duplicados (2026-12-31)

Autor da corrida: Joel Petrica Junior. Unidade: blocos, 1 a 300.000.000.000 blocos.

## SQLite de consulta

- Arquivo: `corrida-blocos-consulta-300b-blocos.sqlite.gz` — https://drive.google.com/file/d/1aV5oTt_HLF7taInPfM7d2XZi-IuZGJJn/view?usp=drivesdk
- `.sqlite.gz`: 38.506.502 bytes, SHA-256 `763108af2d1d9900f7dcdccc5630563384d1959a61aaafbb56562fc9aacdc457`, MD5 `8bacf3da352d236e2f0d6ce8ef590580`. Leitura de volta do Drive baixada e `cmp` idêntica ao local.
- `.sqlite` descomprimido: 90.259.456 bytes, SHA-256 `a6324a943b01d680aa1328517b1f0629aa7e31d6482dfd6658db431084c6f7dc`, MD5 `c51d8387acb1672ee1e7b2c58968620c`, `PRAGMA integrity_check = ok`.
- É cópia derivada de consulta; não substitui ledgers, manifestos e índice auditáveis no Drive.
- Cobertura declarada: 31 pernas contíguas 1–300.000.000.000 blocos; candidatos individuais tamanho>=45 completos; empates de fechamento no SQLite só resumo por padrão/perna e acumulado (linhas individuais nos ledgers apontados na tabela `arquivos`); tamanhos abaixo de 45 só distribuição agregada, como no contrato; contadores opção A.

| Tabela | Linhas | Conteúdo |
|---|---:|---|
| `meta` | 6 | modelo, unidade, cobertura e fonte |
| `pernas` | 31 | fechamento por perna + resumo_json integral |
| `arquivos` | 310 | nome Drive, bytes/SHA-256/MD5 do manifesto, hash local, drive_id e link |
| `candidatos` | 522536 | candidatos tamanho>=45 linha a linha, com sequência |
| `empates_resumo` | 930 | 15 categorias × perna/acumulado × 31 pernas |
| `distribuicao_tamanhos` | 4451 | distribuição por tamanho, perna e acumulado |
| `recordes` | 26 | recordes por perna |
| `verificacao` | 25 | reconciliações da geração |

Reconciliação na geração: candidatos contados nos CSV = 522.536 = acumulado final; empates contados linha a linha nos ledgers = 8.910.059 = acumulado final, padrão a padrão (par_13 474.587; par_17 749.101; par_19 3.440.327; par_37 3.170.252; par_39 328.561; par_79 747.063; dois_pares_13_79 2; dois_pares_17_39 0; dois_pares_19_37 130; triplo_dif1 3; triplo_dif3 7; triplo_dif7 16; triplo_dif9 10; quatro_iguais 0; sem_empate 299.991.089.941 só resumo). Recorde 103 no bloco 86.229.013.795; candidatos >=80 são 4 (103 e três 81). Hash local confere com manifesto em todos os arquivos com cópia local; exceção declarada: contrato histórico das 4 primeiras pernas (4.763 bytes) só está no Drive, o contrato local é a versão posterior de 5.621 bytes — na tabela `arquivos` essas 4 linhas ficam sem caminho local, sem inventar cópia.

## Limpeza de duplicados obsoletos no Drive dos blocos

Varredura da pasta `conserto-blocos-2026-12-28` no Drive conectado: antes 342 arquivos; 310 IDs apontados pelo índice, o próprio índice e 31 duplicados fora do índice. Cada duplicado tinha mesmo nome e mesmos bytes da cópia indexada, MD5 de gzip diferente, cópia indexada com MD5 igual ao manifesto, e conteúdo descomprimido baixado e provado idêntico byte a byte (SHA-256) ao CSV local do ledger. Só esses 31 foram apagados permanentemente, por ordem de Joel; total 182.006.786 bytes. Depois: 312 arquivos na pasta (310 indexados + índice + SQLite), nenhum nome duplicado, nenhum ID indexado faltando.

| Arquivo apagado | Drive ID apagado | Bytes | MD5 apagado | SHA-256 descomprimido (= CSV local) | Cópia indexada mantida |
|---|---|---:|---|---|---|
| `desertos-conserto-blocos-280-290.csv.gz` | `1C95wtff4jrtQlcvHMBOQ0h4n9BEmS7jQ` | 459016 | `7dd4128e1c122c375fea37ebab60ea53` | `40e1a455e83876a5f73c8758bd72fe2425c671c5f050a327f004e9e517258d52` | `1YpS64ksSxtYO6AOoB-O9SNBqCwCter5E` |
| `candidatos-45-103-conserto-blocos-280-290.csv.gz` | `1akg9BlTs6qDDk44CrXJiqcqwVUSAX1mr` | 1183775 | `6e8b57987ba8e4b6d394222e7b50e79d` | `862ccc038536acc428d0de417cdb374f44e42ec9750bc16c53f410838f99447e` | `1DHormgcoEd9xbrjk1pUCUgHX_qdMW3PP` |
| `empates-fechamento-conserto-blocos-280-290.csv.gz` | `1AWG2J5dY2cD0JE7sY3G3eQ9xebzh8rWn` | 9534433 | `2040bb796cab8297e223a6e8e2f4ea41` | `fbb4bf04d034af54bf767d1c9eabf6780393d15f29f8ea949ebed6a21926886e` | `1brs2YrMscEGSo5CS_aRBrNGqqNi78zyH` |
| `desertos-conserto-blocos-240-250.csv.gz` | `1uLoLm0vxyJWnEAhJeZq-Bw1IIEdIsBsh` | 454466 | `d0a779987a27e24bb96de54bce9e52bb` | `edf777a5dd28a2097cb89bc5490b2208e859e700fdb67034db8cc224abb41369` | `10PMdctw0DPVtYgsgatcBrzTw2c9sNAZD` |
| `candidatos-45-103-conserto-blocos-240-250.csv.gz` | `1wofwIl9cYQDI4HBUeYKyHWuXw9JYtP4b` | 1181136 | `4e3b74a96be9f3bf72bbabbd1877ffa5` | `4f08579816fc323d8182c299354f3d2585e12410d83a33aa10ebbe8e02bbe565` | `1z1681puTLV48X2zDCZQ1O4N7PSmqdAVq` |
| `empates-fechamento-conserto-blocos-240-250.csv.gz` | `1b_T8diXQoStfROX9EXXlJ2MibvWrWvjK` | 3088821 | `7086cb233791623b08bd3040ee0e861e` | `73b93e1eadd6eb4d14d261383123b8f8426ed35b250b44c3d9edcc48f4701e05` | `1EJOF0IG7MlQyUBeARfThqXAHdXi_kHEQ` |
| `desertos-conserto-blocos-200-210.csv.gz` | `11HRfNVeT64kYLtH7gRpx3omJvmGK0dtV` | 446123 | `c4db1135f402a40e3b5787ab95e5848f` | `aa59833f3f1b0601a0846c9f21a48e49d3acc5fed6047d9ca94a290e26d266cc` | `1tDUPQi_RR6QH_XQUhKH5byR9KD3M5jgX` |
| `candidatos-45-103-conserto-blocos-200-210.csv.gz` | `1UUefqz_gSu9MDSW13sY-aua3INjrRv2O` | 1158311 | `a9f56021fd3684d6a5be3057b3ab32cf` | `68aca3040361bd82abf01d6ca0d1ab3e0af05d17325a33569a80307993d49919` | `1vIPvknB0UjA1cGsw4xAKuUhJ_HFRTPM4` |
| `empates-fechamento-conserto-blocos-200-210.csv.gz` | `131W1jmmiDhL-JfFOkJiihKxP27dAt8L7` | 6572292 | `2d6012575ffbba87ca60d2d3db5647da` | `dcb543b02a62933e703eeecedb1883bede57120379d216877b418f4525d5b3e7` | `1npnA5dusXupq6So03wk4iMRsrHWxkyr5` |
| `desertos-conserto-blocos-190-200.csv.gz` | `1O5fAKB68dcYauBZB3bFGC9CKJ6yf8HW2` | 451318 | `dd1f494f12f0a607eddbb2b52f7ef1cf` | `0a0e4c86968fa6b9b1ea7bc7368fe77d0d988e01a7d7728d08ac85ef8c6d5d98` | `1SiZrAPP_eyMupJBlxf9YvtGGpgBMb8EY` |
| `candidatos-45-103-conserto-blocos-190-200.csv.gz` | `1nm0tRMcVmXvkZQEwl4ZvxK_qi7ukUzha` | 1175705 | `472194bd60a0ea5054d2418f373b49ff` | `6bea27033b81129e3a205b1462e7ae0c8a33e96522694e3f629cc2584935a90f` | `1sLNayUDdHnBBj_CP85cMmTU4e-FE4qbZ` |
| `empates-fechamento-conserto-blocos-190-200.csv.gz` | `1x7s5c6D5Yjt8uM7x1aUNCCJ_Cti2Epm7` | 610543 | `bfadfeeeafbc76ef47c20bfdd0e781be` | `fe4fb936be411d23a4b2542e8d18b4940ce23ccfb14ddbeee131d440170ae4cb` | `1gvxrFHitq-U27nTI9sZN0edrjKmbLae8` |
| `desertos-conserto-blocos-150-160.csv.gz` | `1oaKMIeril7EllHvLweaS0cLKYmy7f0OR` | 436374 | `946dfa8b190522ceb920431270789c05` | `49eb7ade6ad1895410565c0bdf245d1d5f941fda27e8593072e0e34e66e47f19` | `1bP-4CuMhLIfxe984o_juTxhCngJUuGLo` |
| `candidatos-45-103-conserto-blocos-150-160.csv.gz` | `1aJosO78N2dWjeWs0c-_gBiH8SD4Lip0C` | 1132107 | `4fd4b7334652f08404cd3d52548c9a43` | `b94d1b4be6a7259de0d1815a06d3a38fc9079623b5fe1143cf5048a4d0dc9e7f` | `11hQkt8XreVSY7-wmwqVS5dntkvdr4jKe` |
| `empates-fechamento-conserto-blocos-150-160.csv.gz` | `1DFM3V1ubZk2OXT_fEbXuBk7k8Wzb188l` | 2655171 | `cdf0cd2dcd3c94575f49498c60348f47` | `3f863f2ba6a25992a71496053b205cbf1889b1f4d9f6ac8bfef5bcf43407be12` | `1I0aal-SY3dadnEHl_HxlWlDXfEN7hUgz` |
| `empates-fechamento-conserto-blocos-140-150.csv.gz` | `1f56ONSzLQ23ysEYLPEPIT0m3oNRst2Yg` | 4213467 | `3b0674239990c23ec551af60b722dcd5` | `0659fa1f9504d03a6a38c414f3545376814792897c05fb6aed9a9c81f9acf2de` | `1_KQZE1ZADIY1w-kdRqz5CqWD5I8yRivV` |
| `empates-fechamento-conserto-blocos-60-70.csv.gz` | `1XuPusQFuOlawr0gr7H6wMbadUmIhAY2k` | 3226976 | `2843e1d478a17dcdb687b712409cfebd` | `eae39dadbabfd19947f29f707d587ec5475c7afe844a2f066a6769e54475da50` | `13GQ6PIgCHZomt2OY6o_HDcXPcNX-MoW0` |
| `empates-fechamento-conserto-blocos-20-30.csv.gz` | `1Zkaf8t9dBIgyd_b7YjcXKhImx8brrilX` | 14649858 | `758ab1bed27bbf4122c139ff6e6bc2f0` | `16a8f725cec929dea8915c8fc1d405aa1f2ee6525f3f6ca54b183faf5f731756` | `1SgGmWR-QrwsBOK_5rXuhx21WXTe_153R` |
| `desertos-conserto-blocos-20-30.csv.gz` | `1OwpwcNwzMBWhMwJVVlyfltsRTF1UF8iv` | 383461 | `2c1000401c8fb3857e64dbc8ffef2c62` | `2e45ed2e2457fd0a922efcd8f64b4b9a5dd5da66114ab50182c686d61879184b` | `1XChBjEOTkl99fm4OtIW2D8yhuzq9IsV5` |
| `candidatos-45-103-conserto-blocos-20-30.csv.gz` | `1y4PJLiTLeQspnlbaabZxlulbb5VKLtiP` | 971669 | `c86a31e6161085ea0ffb24942185f532` | `9523c80a5a76569a03a09171ffbe98136616b228dda23039f2bdde75e7b3ad5d` | `1WEstyvUzeiRciAm1IXy9mkJ5Fav9JPOk` |
| `empates-fechamento-conserto-blocos-20-30.csv.gz` | `1unuDP4_P_QtSXymUxkRXXaDbVk-6wGg9` | 14649858 | `eb85c57cb3e678b159beb2d18338d38d` | `16a8f725cec929dea8915c8fc1d405aa1f2ee6525f3f6ca54b183faf5f731756` | `1SgGmWR-QrwsBOK_5rXuhx21WXTe_153R` |
| `desertos-conserto-blocos-0-10.csv.gz` | `1YV6ATwHdb3Mzzc8JM1e1lVownQE07yJs` | 329294 | `85bc8cff23f4526923c3a18f0c69e8b6` | `fd474dbdc851b9f8c6fe40e1d02eae7259ba8c126e464c725122dca69958401b` | `1xOgCsjjIUifuP441OWx6UvlAszY7Qm-9` |
| `candidatos-45-103-conserto-blocos-0-10.csv.gz` | `15tpyFrJeo2s62SlK1kpEDDh-F2U8F4Bt` | 820580 | `f84e90d6157053034c16610e5306d002` | `9f69fe83bf63c33b5e415b4c9a56bb07de77a927895c550ac981582580be44ab` | `1PS2u9QdFqcXDahDnUpbCLqtu2Nqi7lnJ` |
| `empates-fechamento-conserto-blocos-0-10.csv.gz` | `1LBmtV0zCI-gsYz-9LF6CHvOAfh-wAsJ2` | 27480571 | `17c4e6923026135f88f040ac00a25324` | `3b35fd17154a2e6aebbee0f3840961888716966fa72aab86fb66e70e3d9ac701` | `1iI0kq7u1HG8Q3Y2ON5JFerpg03fLzrwj` |
| `desertos-conserto-blocos-0-10.csv.gz` | `1_KdV9LOLEsP0KxOdkew5UKn8KUPvqE7X` | 329294 | `02b16174311349fd3b08792546d2eb96` | `fd474dbdc851b9f8c6fe40e1d02eae7259ba8c126e464c725122dca69958401b` | `1xOgCsjjIUifuP441OWx6UvlAszY7Qm-9` |
| `candidatos-45-103-conserto-blocos-0-10.csv.gz` | `1ueUd_2mPMHoIcoOgVDsnhjAliQi1XDBj` | 820580 | `bf706f85ddc117543a02d1fb0167d329` | `9f69fe83bf63c33b5e415b4c9a56bb07de77a927895c550ac981582580be44ab` | `1PS2u9QdFqcXDahDnUpbCLqtu2Nqi7lnJ` |
| `empates-fechamento-conserto-blocos-0-10.csv.gz` | `1XZ8RpLIm1jXY9WIlbWtvOAKOUmUfiNGs` | 27480571 | `bf6f4e50a0c9f5f295ef1a2d9b28735e` | `3b35fd17154a2e6aebbee0f3840961888716966fa72aab86fb66e70e3d9ac701` | `1iI0kq7u1HG8Q3Y2ON5JFerpg03fLzrwj` |
| `desertos-conserto-blocos-0-10.csv.gz` | `1MARgmyGOHiPKG1A75Ess0JrBv2OT0Clx` | 329294 | `6900513c0b3f7ee1870b98b7a0960ea2` | `fd474dbdc851b9f8c6fe40e1d02eae7259ba8c126e464c725122dca69958401b` | `1xOgCsjjIUifuP441OWx6UvlAszY7Qm-9` |
| `candidatos-45-103-conserto-blocos-0-10.csv.gz` | `1WaNAp0fr5Wt4uoTilcASbSqIw0meUbA0` | 820580 | `06a501131361a12d4dc50d71321d60cb` | `9f69fe83bf63c33b5e415b4c9a56bb07de77a927895c550ac981582580be44ab` | `1PS2u9QdFqcXDahDnUpbCLqtu2Nqi7lnJ` |
| `empates-fechamento-conserto-blocos-0-10.csv.gz` | `1IoQ014sr-kwNh8efBFFsRrX_m0TerdFf` | 27480571 | `09f1a3aad1ae39deec15d4bc978cc9a9` | `3b35fd17154a2e6aebbee0f3840961888716966fa72aab86fb66e70e3d9ac701` | `1iI0kq7u1HG8Q3Y2ON5JFerpg03fLzrwj` |
| `empates-fechamento-conserto-blocos-0-10.csv.gz` | `1gdyxJyGxR22RcvF9Sd7lFr8JcvhJBDKh` | 27480571 | `a795504fc9be65885604fb7a0d13c3be` | `3b35fd17154a2e6aebbee0f3840961888716966fa72aab86fb66e70e3d9ac701` | `1iI0kq7u1HG8Q3Y2ON5JFerpg03fLzrwj` |

Nada além desses 31 foi apagado nesta limpeza. Os 3 manifestos duplicados obsoletos já tinham sido apagados antes, também por ordem de Joel.
