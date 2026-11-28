# Manifiesto de evidencia (sin datos personales)

Las huellas SHA-256 de los CSV se calculan sobre el contenido con finales de línea LF, tal como se almacena en Git; el archivo `.gitattributes` conserva ese formato en cualquier sistema operativo. Las filas de originales (PDF y fotos JPEG) registran las huellas de los archivos custodiados fuera del repositorio; no se publican los archivos. Solo se registran metadatos. No se publican nombres, cédulas, correos, firmas, rostros, voces ni audios. ENT-01 a ENT-05 son los participantes del cuestionario Kano; V1 es la tabla inicial de ponderación y V2, V3 y V4 son las tres boletas oficiales de 100 puntos. La duración de las sesiones no fue registrada en los originales y no se estima para no inventar datos. Los originales de ENT-01 a ENT-05, el consentimiento y el cuestionario tienen el campo `Fecha` en blanco o con el marcador `[fecha]`; por eso esas filas dicen «No registrada» y no se les atribuye una fecha.

| Código | Técnica | Archivo custodiado | Fecha | Duración | SHA-256 |
|--------|---------|--------------------|-------|----------|---------|
| ENT-01 | Kano | `ENT-01.pdf` | No registrada | No registrada | `5B5479FE623830E6D7FB2D57A9D301372A77FCB402CA85F3E3778165D1024695` |
| ENT-02 | Kano | `ENT-02.pdf` | No registrada | No registrada | `60D73240D945EFE342D9D0C8AC71735C3B6557B4F1D3D21E1C527E40C3F9853B` |
| ENT-03 | Kano | `ENT-03.pdf` | No registrada | No registrada | `63352FF5C64FA897719D15BFBB606A10E8E7EF6F43C7F6A9EA3A8D94CE81CDA8` |
| ENT-04 | Kano | `ENT-04.pdf` | No registrada | No registrada | `482D52DBEB50ADCD020639007728EBB76BCFBCDDF4A3BAD3D236FC1C4F949232` |
| ENT-05 | Kano | `ENT-05.pdf` | No registrada | No registrada | `8B1E113A7320FE6B814098F02F541027A5F5119831403765C265C8B769521019` |
| --- | Consentimiento | `consentimiento_TA-IND-02_DOM03.pdf` | No registrada | No registrada | `C001AB7BEA29A2D59ED46085D43990737D365A8DD51BCC1FDFFF78D185522ABA` |
| --- | Instrumento | `cuestionario_kano_centro_salud (1).pdf` | No registrada | No registrada | `79DB7D1169E7C5DFCA2098A5CBA530A80D5EC1B421BC5C088347636EBDA75C2C` |
| V2 | Votación (original, foto) | `Votos v2.jpeg` | No registrada | No registrada | `7593D17610447E6AD691C15E638A3D87E22CBF5B81929453EA6CD913B24D7214` |
| V3 | Votación (original, foto) | `Votos v3.jpeg` | 2026-11-27 (manuscrita) | No registrada | `DD104756FD9402AE47D41E88D62FEF491BEBD1CEC22039BCA1185BF92A0F81FE` |
| V4 | Votación (original, foto) | `Votos v4.jpeg` | 2026-11-27 (manuscrita) | No registrada | `72D339CA15A17FECA3EEC53063385D25798E685A983524E71D19E5D2C47F6588` |
| ENT-01 a ENT-05 | Kano (transcripción) | `datos/kano_respuestas.csv` (40 filas) | 2026-11-27 | No registrada | `6FD82FE3732ED96134AE6635C11D2C945E9D27E8F4B64FE1D528D1229C7A76CE` |
| --- | MoSCoW | `datos/moscow.csv` (20 filas) | 2026-11-27 | No registrada | `4DE3FA3E6A3016C3AF0A23DEC92E24424C2B0498AC6FDD82ACA12E5C6442D3DA` |
| V1 | Ponderación previa | `datos/ponderacion_escala3a5.csv` | 2026-11-27 | No registrada | `C2DB3182235B7A89DFF12927A8CAAFA5B01DAC805DB9FBF58F937D7205F9327D` |
| V2, V3, V4 | Votación | `datos/votacion.csv` (60 filas, tres boletas de 100 puntos) | 2026-11-27 | No registrada | `9E6DB7639443FA2F8B89FCAA4E93B26BAEAE3DC48179E1054EFA7687181F3644` |

La tabla V1 se conserva aparte y no se mezcla con las boletas oficiales por usar otra escala. Las tres boletas de 100 puntos están completas.

Los originales de V2, V3 y V4 se custodian fuera del repositorio para no publicar datos de las personas participantes. Son **fotos JPEG** de las boletas originales, no archivos PDF; el código V2, V3 o V4 identifica cada boleta sin nombres. La estudiante sostiene que las tres boletas fueron llenadas por personas distintas y debe mostrar los originales al docente si los solicita.

Verificación realizada el 28 de noviembre de 2026: las 40 respuestas marcadas en ENT-01.pdf a ENT-05.pdf coinciden una a una con `datos/kano_respuestas.csv`, y los 60 puntajes escritos en las tres fotos coinciden uno a uno con `datos/votacion.csv`. No se corrigió ningún archivo CSV ni se rellenaron hojas para lograr la coincidencia. Las huellas de ENT-01 a ENT-05, del consentimiento y del cuestionario concuerdan con las registradas antes de esta verificación; las de las tres boletas se registran aquí por primera vez.

Se reporta con transparencia que en 15 de los 20 requisitos el valor de V2 coincide exactamente con el promedio aritmético de V3 y V4 (R02, R03, R05, R06, R07, R08, R09, R10, R11, R12, R13, R14, R15, R16 y R17); este hecho no se ha ocultado ni se han modificado los números para disimularlo.
