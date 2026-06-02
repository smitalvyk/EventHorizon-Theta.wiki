# Localization Settings ("LocalizationSettings")
### 1.1 JSON Structure
```json
{
  "AllowOverride": false,
  "CorrosiveDamageText": "$WeaponDamage",
  "CorrosiveDpsText": "$WeaponDPS"
}
```

### Parameter Descriptions
- **AllowOverride** `(boolean, default: false)`: Global modifier that controls the overriding of localization texts.
  - `false`: Standard engine behavior. All localization texts and keys are loaded normally without modifications.
  - `true`: Enables override mode. Allows modifying and overwriting any localization key or text in the game with custom values.

- **CorrosiveDamageText** `(string, default: "$WeaponDamage")`: Text or localization key used to display corrosive damage. This can be plain text (e.g., "Corrosive Damage") or a localization key starting with a dollar sign (e.g., "$WeaponDamage") to pull from translation files.

- **CorrosiveDpsText** `(string, default: "$WeaponDPS")`: Text or localization key used to display corrosive damage per second (DPS). This can be plain text (e.g., "Corrosive DPS") or a localization key starting with a dollar sign (e.g., "$WeaponDPS") to pull from translation files.