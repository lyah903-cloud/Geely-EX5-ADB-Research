# Architecture / Архитектура

## Public overview

The ECARX Antora 1000 family uses the E04 module and SE1000 SoC, according to [ECARX's public filing and product announcement](REFERENCES.md). The exact board revision and software policy of each regional vehicle must be established separately.

```mermaid
flowchart TD
    A[OEM service authorization policy: unknown] -.-> B[Android debugging configuration]
    B --> C[ADB service and daemon lifecycle]
    D[USB or network transport] --> E[ADB session]
    C --> E
    F[Host authentication] --> E
```

This is a conceptual model of distinct layers, not a verified OEM call graph or an activation procedure. The Android reference implementation is not proof of identical vendor behavior.

| Layer | What we can say | Remaining uncertainty |
|---|---|---|
| OEM policy | Owner diagnostics indicate OEM-managed debugging configuration | Exact decision logic and official eligibility criteria |
| Android framework | ADB management service and daemon are distinct | OEM changes to AOSP |
| Transport | USB transport configuration is distinct from debugger authorization | Supported service configuration for this build |
| Host trust | Host authorization is a separate Android security boundary | Official enrollment process for the vehicle |

The observed E245 Plus snapshot has debugging disabled and the daemon stopped. The existence of engineering menus, a development build designation, or installed diagnostic applications does not establish an authorized ADB session.

## Русское резюме

Первоначальный сервисный допуск, состояние службы Android, транспорт и авторизация компьютера — разные уровни. Условия штатного допуска на нашей сборке не установлены. Схема иллюстрирует общую архитектуру, а не инструкцию активации. Не следует считать наличие инженерных компонентов доказательством возможности открыть ADB.
