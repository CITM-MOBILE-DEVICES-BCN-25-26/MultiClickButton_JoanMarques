**README - Multi-Click Skill Button System**



**Thresholds (Configuració de temps)**



* Long Press (250ms)
* Double Click (150ms) Si acaba el temps --> Short Click.



**Arquitectura i Flux**



* Fase d'Inici (OnPointerDown): Es crea un CancellationTokenSource.
* Fase de Pressió (HandleInputFlow): Si es crida a OnPointerUp abans de temps (250ms) es crida a la següent fase (DetectClickOrDoubleClick), sino es confirma un Long Press.
* Fase d'Espera (DetectClickOrDoubleClick): Si es crida a OnPointerDown dins de temps (150ms) es confirma el Doble Click, sino es confirma un Short Click



**CancellationToken**



* El CancellationToken es passa de la funció principal a les sub-funcions. Això permet que totes estiguin "escoltant" el mateix senyal de cancelar.
* token.ThrowIfCancellationRequested(): A cada frame es comprova si la (\_cts) ha emès un senyal de cancel·lació.
* Neteja de Memòria: Al fer (TriggerAction) es cancel·la qualsevol frame pendent d'esperar en altres tasques i fa el Dispose() del Source per alliberar recursos.



