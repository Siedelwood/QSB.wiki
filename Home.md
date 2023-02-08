# Migrations-Wiki 2.14.8 nach 3.0

Auf dieser Seite sind alle API Funktionen der QSB 2.14.8 aufgelistet. Die erste Funktion gibt Auskunft darüber wie Kompatible diese beiden versionen sind. In der jeweils dritten Spalte der Tabelle steht das Equivalent der QSB 3. Die alte API Funktion ist jeweils auch ein Link auf eine Informationsseite zu der Schnittstelle der Funktion und wie diese sich verändert hat.

| Komp. | Bedeutung |
|-------|-----------|
| 🟥 | Restlos entfernt |
| 🟧 | Schnittstelle ist angepasst |
| 🟨 | Alias vorhanden |
| 🟩 | Ohne Veränderung enthalten |

Idealerweise sollte bei der Migration alle Aufrufe angepasst werden zu denen die Kompatibilitätsangabe nicht auf Grün ist, um einen Sauberen Neustart aller Scripte zu ermöglichen.

| Komp. | Alte API Funktion                 | Neue API Funktion                 |
|-------|-----------------------------------|-----------------------------------|
| 🟧 | [[ActivateIO]] | InteractiveObjectActivate |
| 🟩 | [[AddEntityTypePlaceholder]] | AddEntityTypePlaceholder |
| 🟧 | [[AddHotKey]] | AddShortcutEntry |
| 🟩 | [[AddNamePlaceholder]] | AddNamePlaceholder |
| 🟥 | [[AddSaveGameAction]] | Ersetzt durch Event |
| 🟩 | [[ClearNotes]] | ClearNotes |
| 🟪 | [[Confront]] |  |
| 🟩 | [[ConvertPlaceholders]] | ConvertPlaceholders |
| 🟧 | [[DeactivateIO]] | InteractiveObjectDeactivate |
| 🟩 | [[EndJob]] | EndJob |
| 🟧 | [[EnsureScriptName]] | CreateEntityName |
| 🟩 | [[FailQuest]] | FailQuest |
| 🟩 | [[GetDistance]] | GetDistance |
| 🟨 | [[GetEntitiesOfCategoryInTerritory]] | SearchEntitiesOfCategoryInTerritory |
| 🟩 | [[GetQuestID]] | GetQuestID |
| 🟩 | [[Install]] | Install |
| 🟥 | [[InstanceTable]] | table.copy |
| 🟪 | [[IsLoadscreenVisible]] |  |
| 🟩 | [[IsValidQuest]] | IsValidQuest |
| 🟩 | [[JobIsRunning]] | JobIsRunning |
| 🟨 | [[LocateEntity]] | GetPosition |
| 🟩 | [[LookAt]] | LookAt |
| 🟩 | [[Message]] | Message |
| 🟩 | [[RealTimeGetSecondsPassedSinceGameStart]] | RealTimeGetSecondsPassedSinceGameStart |
| 🟧 | [[RealTimeWait]] | StartRealTimeDelay |
| 🟧 | [[RemoveHotKey]] | RemoveShortcutEntry |
| 🟩 | [[ReplaceEntity]] | ReplaceEntity |
| 🟩 | [[RestartQuest]] | RestartQuest |
| 🟩 | [[ResumeJob]] | ResumeJob |
| 🟪 | [[Round]] | Scheint zu fehlen, war in 3.0 eigentlich drin |
| 🟩 | [[SendCart]] | SendCart |
| 🟧 | [[StartEventJob]] | StartJobByEventType |
| 🟩 | [[StartHiResJob]] | StartHiResJob |
| 🟩 | [[StartJob]] | StartJob |
| 🟩 | [[StartQuest]] | StartQuest |
| 🟩 | [[StaticNote]] | StaticNote |
| 🟩 | [[StopQuest]] | StopQuest |
| 🟥 | [[TraverseTable]] | table.contains |
| 🟧 | [[ValidatePosition]] | IsValidPosition |
| 🟩 | [[WinQuest]] | WinQuest |
|  | [[YieldJob]] | YieldJob |
|  | [[Debug]] |  |
|  | [[Error]] |  |
|  | [[Info]] |  |
|  | [[Log]] |  |
| 🟧 | [[SetLoggingLevel]] | SetLogLevel |
|  | [[Warn]] |  |
|  | [[]] |  |
