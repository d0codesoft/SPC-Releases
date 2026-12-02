# Установка и настройка SPC на Windows x64

## Подготовка

- Windows x64, сборка 17763 или новее, Windows PowerShell 5.1 x64 и права администратора. Политика PowerShell должна разрешать запуск сценариев пакета.
- Для WebServer необходим доверенный TLS-сертификат с DNS-именем сервера и назначением Server Authentication. Поместите его в `LocalMachine\My` и предоставьте SYSTEM доступ к закрытому ключу.
- Для выдачи клиентских сертификатов агентам подготовьте отдельный выпускающий CA в формате PFX с закрытым ключом. Сервер должен доверять цепочке выпускающего CA, а агенты — цепочке TLS-сертификата сервера.
- Разрешите администраторам доступ к TCP 7443, агентам — к TCP 7228 (HTTPS и HTTP/2). Локальная проверка состояния использует loopback TCP 5226.

## WebServer

1. Скачайте установщик Windows x64 и его SHA-256 из одного [выпуска](https://github.com/d0codesoft/SPC-Releases/releases). Команда `Get-FileHash -Algorithm SHA256 -LiteralPath '<путь к EXE>'` вычисляет контрольную сумму для сравнения.
2. Запустите установщик с повышенными правами. Выберите **WebServer** и **Production**. Укажите DNS-имя, порты и отпечаток TLS-сертификата. Для регистрации агентов укажите PFX выпускающего CA и используйте защищённый ввод пароля.
3. Выполните `Get-Service SPC.WebServer` и откройте `https://spc.example.com:7443/`, подставив имя своего сервера.

Для первого входа используйте учётную запись admin. Начальный пароль портала хранится в защищённом хранилище машины. Штатный скрипт возвращает его в виде `SecureString` в повышенной сессии PowerShell.

```powershell
$metadata = Get-ItemProperty 'HKLM:\Software\SPC\Installer'
$config = Join-Path $metadata.DataRoot 'Deployment\installer-deployment.json'
$portalPassword = & "$($metadata.PackagePath)\Scripts\Get-DeploymentAdminPassword.ps1" -ConfigurationFile $config
```

## Agent

1. Настройте активный tenant на сервере. Для создания tenant добавьте в массив `AgentEnrollment:Tenants` запись с полями `Id` (уникальный GUID) и `Name`. Перезапустите WebServer.
2. В портале откройте `/agents/new`, выберите tenant и создайте одноразовое приглашение.
3. На целевой машине запустите установщик с повышенными правами, выберите **Agent** и укажите адрес вида `https://spc.example.com:7228`. При отложенной регистрации служба остаётся остановленной с ручным запуском. Для завершения создайте защищённый файл приглашения на этой же машине и повторите установку.

```powershell
$metadata = Get-ItemProperty 'HKLM:\Software\SPC\Installer'
$secretFile = Join-Path $metadata.DataRoot 'InstallerInput\enrollment.protected'
$token = Read-Host 'Одноразовое приглашение' -AsSecureString
& "$($metadata.BridgePath)\Protect-InstallerSecret.ps1" -OutputPath $secretFile -EnrollmentToken $token
$token.Dispose()
```

Helper ограничивает права доступа к каталогу назначения. Используйте отдельный каталог. Передайте путь к файлу повторному запуску установщика через `/SPC_SECRET_FILE`. Выполните `Get-Service SPC.Agent` и убедитесь в портале, что агент подключён и передаёт данные.

Для установки **Credential Provider** агент должен быть зарегистрирован и запущен. Подтвердите установку компонента отдельно. Проверьте сценарии входа, разблокировки и RDP на тестовой машине с резервным способом входа.

## Настройки, диагностика и обновление

- Настройки WebServer доступны в портале по пути `/server-settings`. Изменение сетевых слушателей требует перезапуска службы.
- При стандартной установке рабочие JSON находятся в `C:\ProgramData\SPC\WebServer\Config` и `C:\ProgramData\SPC\Agent\Config`. Храните пароли, токены и ключи в защищённом хранилище.
- Журналы находятся в `C:\ProgramData\SPC\Logs\Installer` и `C:\ProgramData\SPC\Logs\WebServer`. События агента записываются в журнал Windows **Application**.
- Перед обновлением прочитайте примечания к выпуску и сохраните резервную копию настроек, баз данных и защищённых данных. Затем выберите обновление при запуске установщика нового выпуска.

[Описание системы](overview.md) · [К началу](../README.md)