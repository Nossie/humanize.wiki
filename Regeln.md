# Regeln

Das sind die Regeln von `/humanize-de`, jeweils mit einem Beispiel. Die Nummern sind fest. Eine neue Regel bekommt die nächste freie Nummer, auch wenn sie in einer früheren Gruppe steht. Deshalb steht Regel 28 zwischen 9 und 10.

[English](Rules) · [Nederlands](Regels)

## Wie der Befehl arbeitet

Der Befehl liest zuerst den ganzen Text. Dann schreibt er nur um, was generiert klingt. Sätze, die schon gut sind, bleiben stehen. Er fügt keinen Inhalt hinzu und erklärt seine Änderungen nicht.

## Zwei Arten von Text

Eine Nachricht, ein Post oder die Einleitung einer README darf eine Stimme haben. Dort helfen eine Meinung, wechselnder Rhythmus und „ich“, wo es passt. Steriler Text fällt genauso auf wie Text voller KI-Wörter.

Technische Texte bekommen vereinfachte Sprache. Dazu gehören Anleitungen, Fehlermeldungen, Commit-Messages und Referenzdokumentation. Dort gilt ein Gedanke pro Satz, Aktiv und ein fester Begriff pro Sache. Eine Anweisung ist eine Aufforderung: „Führe die Migration aus“, nicht „Die Migration ist durchzuführen“. Bleib bei einer Anrede, also entweder „du“ oder „Sie“. Richte die Wortwahl am Sprachniveau B1 aus.

Im Zweifel haben die technischen Regeln Vorrang.

## Typisch Deutsch

Generierte Texte auf Deutsch haben ein paar eigene Gewohnheiten:

- Nominalstil wie „die Durchführung der Validierung erfolgt“;
- Leerverben wie „erfolgen“, „stattfinden“ und „vornehmen“;
- Schachtelsätze mit „wobei“, „welche“ und „sodass“;
- steife Präpositionen wie „im Rahmen von“, „hinsichtlich“ und „seitens“;
- übersetztes Englisch wie „Sinn machen“ und „Mehrwert generieren“;
- „Darüber hinaus“ und „Zudem“ am Anfang jedes zweiten Satzes.

> Vorher: Im Rahmen der Qualitätssicherung erfolgt die Durchführung der Validierung seitens des Teams, wobei die Ergebnisse dokumentiert werden, sodass eine Nachvollziehbarkeit gewährleistet ist.
>
> Nachher: Das Team validiert und speichert die Ergebnisse. So lässt sich später nachvollziehen, was getestet wurde.

## Inhalt

### 1. Aufgeblasene Bedeutung

Wörter wie „entscheidender Meilenstein“ und „zeugt von“ machen ein gewöhnliches Ereignis größer, als es ist. Sag, was passiert ist.

> Vorher: Das Release markiert einen entscheidenden Meilenstein in der Entwicklung der Plattform.
>
> Nachher: Mit diesem Release läuft die Plattform auf Kubernetes 1.35.

### 2. Oberflächliche Nachsätze

Ein Nachsatz, der etwas „unterstreicht“ oder „sicherstellt“, fügt selten etwas hinzu. Streiche ihn oder nenne eine echte Quelle.

> Vorher: Das Team hat die Tests erweitert, was sein Engagement für Qualität unterstreicht.
>
> Nachher: Das Team hat vierzig Tests hinzugefügt.

### 3. Vage Zuschreibungen

„Experten sagen“ ohne Namen ist keine Quelle. Nenne, wer es sagt, oder streiche den Satz.

> Vorher: Experten sind sich einig, dass dieser Ansatz sicherer ist.
>
> Nachher: Das BSI empfiehlt diesen Ansatz in der Technischen Richtlinie TR-02102-2.

### 4. Werbesprache

„Bahnbrechend“ und „innovativ“ gehören in einen Prospekt. Beschreibe neutral.

> Vorher: Eine bahnbrechende Lösung, die deinen Workflow auf das nächste Level hebt.
>
> Nachher: Ein Skript, das in einem Schritt ausrollt.

## Sprache

### 5. KI-Vokabular

Manche Wörter kommen in generierten Texten viel häufiger vor als in normalen: „entscheidend“, „nahtlos“, „vielschichtig“, „Zusammenspiel“, „Landschaft“ im übertragenen Sinn. Nimm das gewöhnliche Wort.

> Vorher: Das Tool fügt sich nahtlos in die vielschichtige Landschaft moderner Entwicklung ein.
>
> Nachher: Das Tool funktioniert mit GitLab und GitHub.

### 6. Teure Arten, „ist“ zu sagen

„Fungiert als“, „stellt … dar“ und „verfügt über“ heißen meistens einfach „ist“ oder „hat“.

> Vorher: Das Gateway fungiert als zentraler Zugangspunkt und verfügt über umfassendes Logging.
>
> Nachher: Das Gateway ist der einzige Zugangspunkt und protokolliert jede Anfrage.

### 7. „Nicht nur X, sondern auch Y“

Die Konstruktion tut so, als wäre X selbstverständlich. Sag den Punkt direkt.

> Vorher: Das ist nicht nur ein Backup, sondern auch ein Sicherheitsnetz für das ganze Team.
>
> Nachher: Mit dem Backup stellst du ein gelöschtes Repo innerhalb einer Stunde wieder her.

### 8. Dreierreihen

Generierte Texte nennen fast immer drei Dinge. Nimm die Anzahl, die es wirklich gibt.

> Vorher: Das bringt Geschwindigkeit, Zuverlässigkeit und Flexibilität.
>
> Nachher: Der Build dauert jetzt vier Minuten statt zwölf.

### 9. Synonymwechsel

In der Schule lernt man, Wörter abzuwechseln. In technischen Texten denkt der Leser dann, es gehe um verschiedene Dinge. Wähle ein Wort und bleib dabei.

> Vorher: Starte den Runner. Prüfe danach, ob der Agent läuft. Wenn der Worker nicht reagiert, starte den Executor neu.
>
> Nachher: Starte den Runner. Prüfe danach, ob der Runner läuft. Wenn der Runner nicht reagiert, starte ihn neu.

### 28. Falsche Spannweiten

„Von X bis Y“ klingt nach einer Skala. Liegen X und Y nicht auf einer, zähle die Themen einfach auf.

> Vorher: Die Schulung behandelt alles von Netzwerk bis Governance.
>
> Nachher: Die Schulung behandelt Netzwerk, Zugriffsrechte und Kosten.

## Stil

### 10. Gedankenstriche

Das ist das deutlichste Merkmal generierter Texte. Verwende sie nicht, auch keine Klammern oder Bindestriche als Ersatz. Ein Punkt oder ein Komma funktioniert immer.

> Vorher: Die Migration – sie dauerte drei Wochen – ist abgeschlossen.
>
> Nachher: Die Migration ist abgeschlossen. Sie dauerte drei Wochen.

### 11. Doppelpunkt mitten im Satz

Vor einer Liste oder einem Beispiel ist ein Doppelpunkt in Ordnung. Als Bindeglied mitten im Satz nicht.

> Vorher: Das Ergebnis ist klar: Der Build ist doppelt so schnell.
>
> Nachher: Der Build ist doppelt so schnell.

### 12. Zu viel Fettdruck

Wenn alles fett ist, fällt nichts mehr auf. Setze nicht jeden Namen und jede Abkürzung fett.

> Vorher: Installiere **Terraform** und die **Azure CLI** und melde dich bei **Azure** an.
>
> Nachher: Installiere Terraform und die Azure CLI und melde dich bei Azure an.

### 13. Listen mit fetten Etiketten

Ein fettes Etikett mit Doppelpunkt, das den Satz wiederholt, wird Fließtext. Ein fetter Anfang mit Punkt, gefolgt von neuer Information, ist in Ordnung.

> Vorher: **Leistung:** Die Leistung wurde verbessert.
>
> Nachher: Eine Seite lädt jetzt in 200 ms.

### 14. Überschriften

Deutsche Überschriften folgen der normalen Rechtschreibung. Nicht jedes Wort großschreiben wie im Englischen.

> Vorher: ## Den Runner Installieren Und Konfigurieren
>
> Nachher: ## Den Runner installieren

### 15. Dekorative Emojis

Emojis in Überschriften und Aufzählungen sagen nichts. Entferne sie.

> Vorher: ## 🚀 Erste Schritte
>
> Nachher: ## Erste Schritte

### 16. Anführungszeichen

Im Fließtext stehen deutsche Anführungszeichen. In Code, Befehlen und Konfiguration stehen gerade Anführungszeichen, sonst bricht der kopierte Code.

> Vorher: Er nannte das “Quick Win”. Setze `name` auf „prod“.
>
> Nachher: Er nannte das „Quick Win“. Setze `name` auf "prod".

## Chatbot-Reste

### 17. Chatbot-Sätze

„Ich hoffe, das hilft!“ und „Lass mich wissen, wenn du Fragen hast“ gehören in ein Chatfenster. Entferne sie.

> Vorher: Hier ist die angepasste Konfiguration. Ich hoffe, das hilft!
>
> Nachher: Hier ist die angepasste Konfiguration.

### 18. Schmeicheln

Fang nicht mit einem Lob für die Frage an. Antworte.

> Vorher: Gute Frage! Da hast du völlig recht, das ist verwirrend.
>
> Nachher: Der Port ist in der Security Group gesperrt.

## Füllstoff

### 19. Füllphrasen

„Es ist wichtig zu beachten, dass“ kann immer weg. „Aufgrund der Tatsache, dass“ heißt „weil“.

> Vorher: Es ist wichtig zu beachten, dass der Job aufgrund der Tatsache fehlschlägt, dass das Token abgelaufen ist.
>
> Nachher: Der Job schlägt fehl, weil das Token abgelaufen ist.

### 20. Übertriebene Absicherung

Eine Einschränkung ist in Ordnung. Vier hintereinander nicht.

> Vorher: Das könnte unter Umständen möglicherweise zu Verzögerungen führen.
>
> Nachher: Das kann zu Verzögerungen führen.

### 21. Allgemeine Schlusssätze

„Die Zukunft sieht vielversprechend aus“ passt unter jeden Text. Schließ mit einem Plan oder einer Tatsache, oder hör einfach auf.

> Vorher: Mit diesem Schritt sind wir bestens für die Zukunft gerüstet.
>
> Nachher: Im März ziehen wir auf den neuen Cluster um.

## Jargon

### 22. Abstrakte Metaphern

Wörter wie „Fundament“, „Hebel“, „Ökosystem“ und „Nordstern“ klingen tief und sagen wenig. Nimm das konkrete Wort.

> Vorher: Dieses Modul bildet das Fundament unseres Plattform-Ökosystems.
>
> Nachher: Alle anderen Module nutzen dieses Modul für das Netzwerk.

## Klare Sprache

### 23. Sag, was es tut, nicht wie es sich anfühlt

Könnte der Satz unverändert in einem anderen Projekt stehen? Dann sagt er nichts über dieses. Nenne den Mechanismus oder eine Zahl.

> Vorher: So behältst du deine Datenbank im Griff.
>
> Nachher: Wer eine Spalte ohne Migration umbenennt, lässt den Build fehlschlagen.

### 24. Lange Sätze

Muss der Leser zurückspringen, um den Satz zu verstehen, teile ihn. Steht das Verb erst nach drei Nebensätzen, ist der Satz zu lang.

> Vorher: Wenn du die Variable, die in der Pipeline steht, die zu der Umgebung gehört, in die du ausrollst, änderst, musst du den Lauf neu starten.
>
> Nachher: Ändere die Variable in der Pipeline der Umgebung. Starte danach den Lauf neu.

### 25. Aktiv

Suche nach „wird“, „wurde“, „ist“ oder „sind“ mit Partizip und nenne, wer handelt. Passiv ist in Ordnung, wenn der Handelnde keine Rolle spielt.

> Vorher: Die Zertifikate werden jede Nacht erneuert.
>
> Nachher: cert-manager erneuert die Zertifikate jede Nacht.

### 26. Adverbien

Ein Adverb, das ein schwaches Verb stützt, heißt oft, dass das Verb nicht stimmt. Oder dass eine Zahl fehlt.

> Vorher: Die neue Version ist deutlich schneller.
>
> Nachher: Die neue Version startet in 3 Sekunden statt in 11.

### 27. Das gewöhnliche Wort

„Mittels“, „zwecks“ und „im Falle, dass“ sind steif. „Mit“, „für“ und „wenn“ sagen dasselbe.

> Vorher: Mittels dieses Skripts kann zwecks Zeitersparnis im Falle, dass eine neue Umgebung benötigt wird, diese eingerichtet werden.
>
> Nachher: Mit diesem Skript richtest du eine neue Umgebung schneller ein.

### 29. Gekünstelte Prosa

Bildsprache, ein Aphorismus oder Code als handelnde Person, wo es einen wörtlichen Ausdruck gibt. Sag, was du meinst.

> Vorher: Die State-Datei hält die Wahrheit fest, und die Pipeline fährt darauf mit.
>
> Nachher: Die Pipeline liest die State-Datei, um zu sehen, was schon existiert.

### 30. Überverdichtung

Pfeile, Sätze ohne Verb und weggelassene Artikel wirken effizient, aber der Leser muss sie entschlüsseln. Schreib ganze Sätze. In einer Ersetzungstabelle sind Pfeile in Ordnung.

> Vorher: Token abgelaufen → Job schlägt fehl, kein Retry.
>
> Nachher: Wenn das Token abgelaufen ist, schlägt der Job fehl. Er versucht es nicht erneut.
