<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Учёт рейсов самосвалов</title>
    <style>
        :root {
            --primary: #eab308;
            --primary-hover: #ca8a04;
            --bg: #0f172a;
            --card: #1e293b;
            --text: #f8fafc;
            --text-muted: #94a3b8;
            --border: #334155;
            --danger: #ef4444;
            --success: #22c55e;
            --info: #3b82f6;
            --warning: #f59e0b;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
        }

        body {
            background-color: var(--bg);
            color: var(--text);
            line-height: 1.5;
            padding-bottom: 40px;
        }

        header {
            background-color: var(--card);
            border-bottom: 1px solid var(--border);
            padding: 15px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 100;
            gap: 10px;
            flex-wrap: wrap;
        }

        .logo {
            font-weight: 800;
            font-size: 1.1rem;
            color: var(--primary);
            display: flex;
            align-items: center;
            gap: 8px;
            cursor: default;
            user-select: none;
            -webkit-user-select: none;
        }

        .header-right {
            display: flex;
            align-items: center;
            gap: 10px;
            flex-wrap: wrap;
        }

        .user-pill {
            font-size: 0.82rem;
            background: rgba(34, 197, 94, 0.14);
            color: var(--success);
            border: 1px solid rgba(34, 197, 94, 0.4);
            padding: 5px 10px;
            border-radius: 999px;
            font-weight: 600;
        }

        .container {
            max-width: 1040px;
            margin: 20px auto;
            padding: 0 15px;
        }

        .card {
            background-color: var(--card);
            border: 1px solid var(--border);
            border-radius: 12px;
            padding: 20px;
            margin-bottom: 20px;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.2);
        }

        h2 {
            font-size: 1.2rem;
            margin-bottom: 15px;
            color: var(--text);
        }

        .form-group {
            margin-bottom: 15px;
        }

        label {
            display: block;
            font-size: 0.85rem;
            color: var(--text-muted);
            margin-bottom: 5px;
        }

        input, select, textarea {
            width: 100%;
            padding: 12px;
            border-radius: 8px;
            border: 1px solid var(--border);
            background-color: var(--bg);
            color: var(--text);
            font-size: 1rem;
            outline: none;
            font-family: inherit;
        }

        input.compact-input {
            padding: 9px 10px;
            font-size: 0.92rem;
        }

        input.input-invalid {
            border-color: var(--danger) !important;
            background-color: rgba(239, 68, 68, 0.12);
        }

        input[readonly] {
            background-color: rgba(15, 23, 42, 0.55);
            color: #cbd5e1;
            border-style: dashed;
            cursor: not-allowed;
        }

        textarea {
            resize: vertical;
            min-height: 85px;
        }

        input:not([readonly]):focus, select:focus, textarea:focus {
            border-color: var(--primary);
        }

        .row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 12px;
        }

        .row-3 {
            display: grid;
            grid-template-columns: 1fr 2fr 1fr;
            gap: 12px;
            align-items: end;
        }

        .filter-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 12px;
            margin-bottom: 12px;
        }

        @media (max-width: 720px) {
            .filter-grid { grid-template-columns: 1fr 1fr; }
        }

        @media (max-width: 600px) {
            .row, .row-3, .filter-grid { grid-template-columns: 1fr; }
        }

        button {
            background-color: var(--primary);
            color: #000;
            font-weight: 700;
            border: none;
            padding: 12px 18px;
            border-radius: 8px;
            cursor: pointer;
            font-size: 0.95rem;
            transition: 0.2s;
            width: 100%;
        }

        button:hover { background-color: var(--primary-hover); }

        button.secondary {
            background-color: transparent;
            border: 1px solid var(--border);
            color: var(--text);
            width: auto;
            padding: 8px 14px;
            font-size: 0.85rem;
        }

        button.secondary:hover {
            border-color: var(--primary);
            color: var(--primary);
        }

        button.order-btn {
            background-color: rgba(148, 163, 184, 0.14);
            color: var(--text);
            border: 1px solid var(--border);
            padding: 5px 9px;
            font-size: 0.8rem;
            width: auto;
            margin-right: 4px;
            margin-bottom: 4px;
        }

        button.edit-btn {
            background-color: rgba(59, 130, 246, 0.15);
            color: var(--info);
            border: 1px solid var(--info);
            padding: 6px 10px;
            font-size: 0.8rem;
            width: auto;
            margin-right: 5px;
            margin-bottom: 4px;
        }

        button.history-btn {
            background-color: rgba(245, 158, 11, 0.15);
            color: var(--warning);
            border: 1px solid var(--warning);
            padding: 6px 10px;
            font-size: 0.8rem;
            width: auto;
            margin-right: 5px;
            margin-bottom: 4px;
        }

        button.danger {
            background-color: rgba(239, 68, 68, 0.15);
            color: var(--danger);
            border: 1px solid var(--danger);
            padding: 6px 10px;
            font-size: 0.8rem;
            width: auto;
            margin-bottom: 4px;
        }

        .form-actions {
            display: grid;
            grid-template-columns: 2fr 1fr;
            gap: 10px;
        }

        .mode-switch {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
            margin-bottom: 18px;
            background: var(--bg);
            padding: 6px;
            border-radius: 10px;
            border: 1px solid var(--border);
        }

        .mode-btn {
            background: transparent;
            color: var(--text-muted);
            padding: 10px 12px;
            font-size: 0.9rem;
            border-radius: 7px;
        }

        .mode-btn.active {
            background: var(--primary);
            color: #000;
        }

        .queue-toolbar {
            display: grid;
            grid-template-columns: 1fr 1fr auto;
            gap: 12px;
            align-items: end;
            background: var(--bg);
            padding: 14px;
            border-radius: 10px;
            border: 1px solid var(--border);
            margin-bottom: 15px;
        }

        .queue-pos-badge {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            min-width: 30px;
            height: 30px;
            padding: 0 7px;
            border-radius: 7px;
            background: rgba(234, 179, 8, 0.16);
            border: 1px solid rgba(234, 179, 8, 0.45);
            color: var(--primary);
            font-weight: 800;
            font-size: 0.9rem;
        }

        .save-toast {
            background: rgba(34, 197, 94, 0.15);
            border: 1px solid rgba(34, 197, 94, 0.5);
            color: var(--success);
            padding: 10px 14px;
            border-radius: 8px;
            font-size: 0.88rem;
            margin-bottom: 15px;
            font-weight: 600;
            white-space: pre-line;
        }

        .error-alert {
            background: rgba(239, 68, 68, 0.16);
            border: 1px solid rgba(239, 68, 68, 0.65);
            color: #fca5a5;
            padding: 12px 14px;
            border-radius: 8px;
            font-size: 0.9rem;
            margin-bottom: 15px;
            font-weight: 600;
            line-height: 1.45;
            white-space: pre-line;
        }

        .driver-badge {
            background: rgba(234, 179, 8, 0.15);
            border: 1px solid var(--primary);
            color: var(--primary);
            padding: 12px;
            border-radius: 8px;
            margin-bottom: 15px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 10px;
        }

        .stats-bar {
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 10px;
            background: var(--bg);
            padding: 12px 15px;
            border-radius: 8px;
            margin-bottom: 15px;
            border: 1px solid var(--border);
        }

        .stats-bar span strong {
            color: var(--primary);
            font-size: 1.1rem;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 10px;
        }

        th, td {
            text-align: left;
            padding: 12px 10px;
            border-bottom: 1px solid var(--border);
            font-size: 0.9rem;
            vertical-align: top;
        }

        th {
            color: var(--text-muted);
            font-weight: 600;
        }

        .shift-day { color: #fbbf24; font-weight: 600; }
        .shift-night { color: #60a5fa; font-weight: 600; }

        .garage-tag {
            display: inline-block;
            background: rgba(234, 179, 8, 0.14);
            border: 1px solid rgba(234, 179, 8, 0.45);
            color: #fde047;
            padding: 4px 11px;
            border-radius: 8px;
            font-size: 1.08rem;
            font-weight: 800;
        }

        .edited-badge {
            display: inline-block;
            background: rgba(245, 158, 11, 0.18);
            border: 1px solid rgba(245, 158, 11, 0.5);
            color: #fbbf24;
            padding: 2px 7px;
            border-radius: 6px;
            font-size: 0.75rem;
            font-weight: 700;
            margin-top: 4px;
        }

        .hidden { display: none !important; }
        .hint { font-size: 0.8rem; color: var(--success); margin-top: 4px; }
        .hint-error { font-size: 0.8rem; color: #fca5a5; margin-top: 4px; font-weight: 600; }

        .tabs {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 8px;
            margin-bottom: 20px;
        }

        @media (max-width: 720px) {
            .tabs { grid-template-columns: 1fr 1fr; }
        }

        .tab-btn {
            background: var(--card);
            color: var(--text-muted);
            border: 1px solid var(--border);
            padding: 10px;
            font-size: 0.86rem;
        }

        .tab-btn.active {
            background: var(--primary);
            color: #000;
            border-color: var(--primary);
        }

        .modal-overlay {
            position: fixed;
            inset: 0;
            background: rgba(0,0,0,0.75);
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 15px;
            z-index: 200;
        }

        .modal {
            background: var(--card);
            border: 1px solid var(--border);
            border-radius: 12px;
            padding: 25px;
            width: 100%;
            max-width: 460px;
            max-height: 90vh;
            overflow-y: auto;
        }

        .audit-item {
            background: var(--bg);
            border: 1px solid var(--border);
            border-radius: 8px;
            padding: 10px 12px;
            margin-bottom: 10px;
            font-size: 0.85rem;
        }
    </style>
</head>
<body>

<header>
    <div class="logo" id="appLogo" onclick="handleLogoSecretClick()">🚛 УЧЁТ РЕЙСОВ</div>
    <div class="header-right">
        <span id="syncStatusPill" class="user-pill">Локальный режим</span>
        <span id="activeOperatorBadge" class="user-pill hidden"></span>
        <button id="homeHeaderBtn" class="secondary hidden" onclick="goToHomePage()">На главную</button>
        <button id="logoutHeaderBtn" class="secondary hidden" onclick="logoutAdmin()">Выйти</button>
    </div>
</header>

<div class="container">

    <!-- ==================== ТОЛЬКО ПОИСК ДЛЯ ВОДИТЕЛЕЙ ==================== -->
    <div id="driverView">
        <div class="card">
            <h2>Проверка рейсов</h2>
            <p style="font-size: 0.85rem; color: var(--text-muted); margin-bottom: 15px;">
                Введите ваш <strong>табельный номер</strong> или <strong>гаражный номер самосвала</strong> и нажмите «Найти рейсы».
            </p>
            <div id="driverSearchAlert" class="error-alert hidden"></div>
            <div class="row" style="margin-bottom: 12px;">
                <div class="form-group" style="margin-bottom:0;">
                    <label>Табельный номер (только цифры)</label>
                    <input type="text" inputmode="numeric" pattern="[0-9]*" id="searchTabelInput" placeholder="Например: 1045"
                           oninput="enforceDigitsOnly(this); hideDriverSearchAlert();"
                           onkeydown="if(event.key==='Enter'){event.preventDefault(); searchDriverTrips();}">
                </div>
                <div class="form-group" style="margin-bottom:0;">
                    <label>Гаражный номер самосвала</label>
                    <input type="text" inputmode="numeric" pattern="[0-9]*" id="searchGarageInput" placeholder="Например: 052"
                           oninput="enforceDigitsOnly(this); hideDriverSearchAlert();"
                           onkeydown="if(event.key==='Enter'){event.preventDefault(); searchDriverTrips();}">
                </div>
            </div>
            <button onclick="searchDriverTrips()">Найти рейсы</button>
        </div>

        <div id="driverResultsSection" class="card hidden">
            <div class="driver-badge">
                <div>
                    <div style="font-size: 0.8rem; color: var(--text-muted);">Результат поиска:</div>
                    <strong id="foundDriverSummary" style="font-size: 1.05rem;">—</strong>
                </div>
                <div style="text-align: right;">
                    <div style="font-size: 0.8rem; color: var(--text-muted);">Параметры:</div>
                    <strong id="foundSearchParams">—</strong>
                </div>
            </div>

            <div class="row" style="margin-bottom: 15px;">
                <div class="form-group" style="margin-bottom:0;">
                    <label>Фильтр по дате</label>
                    <input type="date" id="filterDate" onchange="renderDriverTable()">
                </div>
                <div class="form-group" style="margin-bottom:0;">
                    <label>Фильтр по смене</label>
                    <select id="filterShift" onchange="renderDriverTable()">
                        <option value="all">Все смены (День + Ночь)</option>
                        <option value="День">☀️ День</option>
                        <option value="Ночь">🌙 Ночь</option>
                    </select>
                </div>
            </div>

            <div style="margin-bottom: 15px; text-align: right;">
                <button class="secondary" onclick="resetFilters()" style="font-size: 0.8rem; padding: 5px 10px;">Сбросить фильтры</button>
            </div>

            <div class="stats-bar">
                <span>Найдено смен: <strong id="totalShiftsCount">0</strong></span>
                <span>Всего рейсов: <strong id="totalTripsSum">0</strong></span>
            </div>

            <div style="overflow-x: auto;">
                <table>
                    <thead>
                        <tr>
                            <th>Дата</th>
                            <th>Смена</th>
                            <th>Гаражный №</th>
                            <th>Водитель / Табель</th>
                            <th>Рейсов</th>
                        </tr>
                    </thead>
                    <tbody id="driverTripsTableBody"></tbody>
                </table>
            </div>
        </div>
    </div>

    <!-- ==================== КАБИНЕТ ДИСПЕТЧЕРА ==================== -->
    <div id="adminView" class="hidden">
        <div class="tabs">
            <button class="tab-btn active" id="tabAddBtn" onclick="switchAdminTab('add')">➕ Внести рейсы</button>
            <button class="tab-btn" id="tabDriversBtn" onclick="switchAdminTab('drivers')">👥 База водителей</button>
            <button class="tab-btn" id="tabGaragesBtn" onclick="switchAdminTab('garages')">🚜 База самосвалов</button>
            <button class="tab-btn" id="tabHistoryBtn" onclick="switchAdminTab('history')">📋 Журнал рейсов</button>
        </div>

        <div id="adminAddTab" class="card">
            <h2>Внесение рейсов за смену</h2>
            <div class="mode-switch">
                <button type="button" id="modeQueueBtn" class="mode-btn active" onclick="switchEntryMode('queue')">⚡ По списку самосвалов</button>
                <button type="button" id="modeSingleBtn" class="mode-btn" onclick="switchEntryMode('single')">✍️ По одному</button>
            </div>
            <div id="saveToast" class="save-toast hidden"></div>
            <div id="duplicateErrorAlert" class="error-alert hidden"></div>

            <div id="entryQueueMode">
                <div class="queue-toolbar">
                    <div class="form-group" style="margin-bottom:0;">
                        <label>Дата смены *</label>
                        <input type="date" id="queueDate" onchange="syncSharedDate('queueDate')">
                    </div>
                    <div class="form-group" style="margin-bottom:0;">
                        <label>Смена *</label>
                        <select id="queueShift" onchange="syncSharedShift('queueShift')">
                            <option value="День">☀️ День</option>
                            <option value="Ночь">🌙 Ночь</option>
                        </select>
                    </div>
                    <button type="button" class="secondary" onclick="clearQueueInputsOnly()">Очистить поля</button>
                </div>

                <div class="stats-bar">
                    <span>Самосвалов в очереди: <strong id="queueGaragesCount">0</strong></span>
                    <span>Рейсов к записи: <strong id="queueTripsSum">0</strong></span>
                </div>

                <div style="overflow-x: auto;">
                    <table>
                        <thead>
                            <tr>
                                <th style="width:54px;">№</th>
                                <th>Самосвал</th>
                                <th style="width:140px;">Табель</th>
                                <th>Водитель</th>
                                <th style="width:120px;">Рейсов</th>
                            </tr>
                        </thead>
                        <tbody id="queueEntryTableBody"></tbody>
                    </table>
                </div>

                <div style="margin-top: 16px;">
                    <button type="button" onclick="saveQueueTrips()">Сохранить заполненные рейсы</button>
                </div>
            </div>

            <div id="entrySingleMode" class="hidden">
                <form onsubmit="addTripRecord(event)">
                    <div class="row">
                        <div class="form-group">
                            <label>Табельный номер *</label>
                            <input type="text" inputmode="numeric" id="adminTabel" required placeholder="Введите табель" oninput="enforceDigitsOnly(this); autoFillDriverName();">
                            <div id="autoFillStatus" class="hint"></div>
                        </div>
                        <div class="form-group">
                            <label>Водитель (из базы)</label>
                            <input type="text" id="adminFullName" readonly tabindex="-1">
                        </div>
                    </div>
                    <div class="form-group">
                        <label>Гаражный номер самосвала *</label>
                        <input type="text" inputmode="numeric" id="adminGarage" required placeholder="Например: 052" oninput="enforceDigitsOnly(this); autoFillGarageInfo();">
                        <div id="garageFillStatus" class="hint"></div>
                    </div>
                    <div class="form-group">
                        <label>Количество рейсов *</label>
                        <input type="number" id="adminTrips" min="1" max="100" required placeholder="Например: 12">
                    </div>
                    <div class="row">
                        <div class="form-group">
                            <label>Дата *</label>
                            <input type="date" id="adminDate" required onchange="syncSharedDate('adminDate')">
                        </div>
                        <div class="form-group">
                            <label>Смена *</label>
                            <select id="adminShift" required onchange="syncSharedShift('adminShift')">
                                <option value="День">☀️ День</option>
                                <option value="Ночь">🌙 Ночь</option>
                            </select>
                        </div>
                    </div>
                    <button type="submit">Сохранить рейсы</button>
                </form>
            </div>
        </div>

        <div id="adminDriversTab" class="card hidden">
            <h2>База водителей</h2>
            <form onsubmit="registerDriverInBase(event)" style="margin-bottom: 20px;">
                <div class="row-3">
                    <div class="form-group" style="margin-bottom:0;">
                        <label>Табельный № *</label>
                        <input type="text" inputmode="numeric" id="baseDriverTabel" required placeholder="1045" oninput="enforceDigitsOnly(this)">
                    </div>
                    <div class="form-group" style="margin-bottom:0;">
                        <label>Фамилия Имя *</label>
                        <input type="text" id="baseDriverName" required placeholder="Петров Алексей">
                    </div>
                    <button type="submit">Добавить</button>
                </div>
            </form>
            <div style="overflow-x: auto;">
                <table>
                    <thead><tr><th>Табель №</th><th>Фамилия Имя</th><th style="text-align:right;">Действия</th></tr></thead>
                    <tbody id="driversBaseTableBody"></tbody>
                </table>
            </div>
        </div>

        <div id="adminGaragesTab" class="card hidden">
            <h2>База самосвалов</h2>
            <form onsubmit="registerGarageInBase(event)" style="margin-bottom: 20px;">
                <div class="row-3">
                    <div class="form-group" style="margin-bottom:0;">
                        <label>Гаражный № *</label>
                        <input type="text" inputmode="numeric" id="baseGarageNumber" required placeholder="052" oninput="enforceDigitsOnly(this)">
                    </div>
                    <div class="form-group" style="margin-bottom:0;">
                        <label>Модель / Примечание</label>
                        <input type="text" id="baseGarageNote" placeholder="КАМАЗ-6520">
                    </div>
                    <button type="submit">Добавить</button>
                </div>
            </form>
            <div style="overflow-x: auto;">
                <table>
                    <thead><tr><th style="width:70px;">№</th><th>Гаражный №</th><th>Примечание</th><th style="text-align:right;">Действия</th></tr></thead>
                    <tbody id="garagesBaseTableBody"></tbody>
                </table>
            </div>
        </div>

        <div id="adminHistoryTab" class="card hidden">
            <h2>Журнал всех рейсов</h2>
            <div class="filter-grid">
                <input type="text" id="adminFilterTabel" placeholder="Табель или ФИО" oninput="renderAdminTable()">
                <input type="text" inputmode="numeric" id="adminFilterGarage" placeholder="Гаражный №" oninput="enforceDigitsOnly(this); renderAdminTable();">
                <input type="date" id="adminFilterDate" onchange="renderAdminTable()">
                <select id="adminFilterShift" onchange="renderAdminTable()">
                    <option value="all">Все смены</option>
                    <option value="День">День</option>
                    <option value="Ночь">Ночь</option>
                </select>
            </div>
            <div class="stats-bar">
                <span>Записей: <strong id="adminFilteredCount">0</strong></span>
                <span>Сумма рейсов: <strong id="adminFilteredTripsSum">0</strong></span>
            </div>
            <div style="overflow-x: auto;">
                <table>
                    <thead><tr><th>Дата / Смена</th><th>Гараж / Водитель</th><th>Рейсы</th><th style="text-align:right;">Действия</th></tr></thead>
                    <tbody id="adminTripsTableBody"></tbody>
                </table>
            </div>
        </div>
    </div>

</div>

<!-- Модалка входа диспетчера -->
<div id="authModal" class="modal-overlay hidden">
    <div class="modal">
        <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:15px;">
            <h2 id="authModalTitle" style="margin:0;">Вход диспетчера</h2>
            <button class="secondary" onclick="closeAuthModal()" style="padding:4px 10px;">✕</button>
        </div>
        <p id="authModalDesc" style="font-size: 0.85rem; color: var(--text-muted); margin-bottom: 15px;"></p>
        <form onsubmit="handleAuth(event)">
            <div class="form-group">
                <label>Логин</label>
                <input type="text" id="authLogin" required>
            </div>
            <div class="form-group">
                <label>Пароль</label>
                <input type="password" id="authPassword" required>
            </div>
            <button type="submit" id="authSubmitBtn">Войти</button>
        </form>
    </div>
</div>

<!-- Модалка редактирования -->
<div id="editTripModal" class="modal-overlay hidden">
    <div class="modal">
        <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:15px;">
            <h2 style="margin:0;">Изменение записи</h2>
            <button class="secondary" onclick="closeEditModal()" style="padding:4px 10px;">✕</button>
        </div>
        <form onsubmit="saveEditedTrip(event)">
            <input type="hidden" id="editTripId">
            <div class="form-group"><label>Табель *</label><input type="text" inputmode="numeric" id="editTripTabel" required oninput="enforceDigitsOnly(this)"></div>
            <div class="form-group"><label>Гаражный № *</label><input type="text" inputmode="numeric" id="editTripGarage" required oninput="enforceDigitsOnly(this)"></div>
            <div class="form-group"><label>Дата *</label><input type="date" id="editTripDate" required></div>
            <div class="form-group"><label>Смена *</label><select id="editTripShift"><option value="День">День</option><option value="Ночь">Ночь</option></select></div>
            <div class="form-group"><label>Рейсов *</label><input type="number" id="editTripTrips" min="1" max="100" required></div>
            <button type="submit">Сохранить</button>
        </form>
    </div>
</div>

<!-- Модалка истории -->
<div id="historyModal" class="modal-overlay hidden">
    <div class="modal">
        <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:15px;">
            <h2 style="margin:0;">История изменений</h2>
            <button class="secondary" onclick="closeHistoryModal()" style="padding:4px 10px;">✕</button>
        </div>
        <div id="historyModalContent"></div>
    </div>
</div>

<script>
    const FIREBASE_CONFIG = {
        apiKey: "AIzaSyDeRip-U4mR9A8u1SS9TJWngKaJUp0nk28",
        authDomain: "turbayreys.firebaseapp.com",
        databaseURL: "https://turbayreys-default-rtdb.asia-southeast1.firebasedatabase.app",
        projectId: "turbayreys",
        storageBucket: "turbayreys.firebasestorage.app",
        messagingSenderId: "539970354149",
        appId: "1:539970354149:web:bf08aff59b62c586048d0c",
        measurementId: "G-RRFVVN3KVY"
    };

    const SESSION_KEY = 'dump_admin_session';

    function safeJsonParse(key, fallback) {
        try {
            const raw = localStorage.getItem(key);
            return raw ? JSON.parse(raw) : fallback;
        } catch (e) { return fallback; }
    }

    let driversMap = safeJsonParse('dump_drivers_map', {});
    let garagesMap = safeJsonParse('dump_garages_map', {});
    let garagesOrder = safeJsonParse('dump_garages_order', []);
    let tripsLog = safeJsonParse('dump_trips_log', []);
    let adminAccount = safeJsonParse('dump_admin_acc_v2', null);
    let queueDrafts = {};

    let isAdminLoggedIn = false;
    let currentOperator = null;
    let currentSearch = { tabel: '', garage: '' };
    let logoClickCount = 0;
    let logoClickTimer = null;

    async function sha256Hex(text) {
        const enc = new TextEncoder().encode(text);
        const buf = await crypto.subtle.digest('SHA-256', enc);
        return Array.from(new Uint8Array(buf)).map(b => b.toString(16).padStart(2, '0')).join('');
    }

    function hasCloudDb() {
        return Boolean(FIREBASE_CONFIG.databaseURL && FIREBASE_CONFIG.databaseURL.startsWith('http'));
    }

    function updateSyncBadge(text) {
        const el = document.getElementById('syncStatusPill');
        if (el) el.textContent = text;
    }

    async function pushToCloud() {
        if (!hasCloudDb()) return;
        try {
            const url = `${FIREBASE_CONFIG.databaseURL.replace(/\/$/, '')}/dump_state.json`;
            const res = await fetch(url, {
                method: 'PUT',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({
                    driversMap,
                    garagesMap,
                    garagesOrder,
                    tripsLog,
                    updatedAt: Date.now()
                })
            });
            if (!res.ok) {
                updateSyncBadge('Облако: нет доступа');
                return;
            }
            updateSyncBadge('Облако: синхронизировано');
        } catch (e) {
            updateSyncBadge('Облако: ошибка связи');
        }
    }

    async function pullFromCloud() {
        if (!hasCloudDb()) {
            updateSyncBadge('Локальный режим');
            return;
        }
        try {
            const url = `${FIREBASE_CONFIG.databaseURL.replace(/\/$/, '')}/dump_state.json`;
            const res = await fetch(url);
            if (!res.ok) {
                updateSyncBadge('Облако: проверьте правила');
                return;
            }
            const data = await res.json();
            if (data && typeof data === 'object') {
                if (data.driversMap) driversMap = data.driversMap;
                if (data.garagesMap) garagesMap = data.garagesMap;
                if (Array.isArray(data.garagesOrder)) garagesOrder = data.garagesOrder;
                if (Array.isArray(data.tripsLog)) tripsLog = data.tripsLog;
                saveLocalOnly();
                updateSyncBadge('Облако: актуально');
                if (document.getElementById('driverResultsSection') && !document.getElementById('driverResultsSection').classList.contains('hidden')) {
                    renderDriverTable();
                }
            } else {
                updateSyncBadge('Облако: подключено');
            }
        } catch (e) {
            updateSyncBadge('Облако: офлайн');
        }
    }

    function saveLocalOnly() {
        normalizeGaragesOrder();
        try { localStorage.setItem('dump_drivers_map', JSON.stringify(driversMap)); } catch (e) {}
        try { localStorage.setItem('dump_garages_map', JSON.stringify(garagesMap)); } catch (e) {}
        try { localStorage.setItem('dump_garages_order', JSON.stringify(garagesOrder)); } catch (e) {}
        try { localStorage.setItem('dump_trips_log', JSON.stringify(tripsLog)); } catch (e) {}
    }

    function saveData() {
        saveLocalOnly();
        pushToCloud();
    }

    function normalizeCode(val) {
        const digits = String(val || '').replace(/\D+/g, '');
        if (!digits) return '';
        return digits.replace(/^0+/, '') || '0';
    }

    function enforceDigitsOnly(inputEl) {
        if (!inputEl) return;
        const cleaned = inputEl.value.replace(/\D+/g, '');
        if (inputEl.value !== cleaned) inputEl.value = cleaned;
    }

    function escapeHtml(str) {
        if (!str) return '';
        return String(str)
            .replace(/&/g, '&amp;')
            .replace(/</g, '&lt;')
            .replace(/>/g, '&gt;')
            .replace(/"/g, '&quot;');
    }

    function formatDateRu(dateStr) {
        if (!dateStr) return '';
        const [y, m, d] = dateStr.split('-');
        return `${d}.${m}.${y}`;
    }

    function getNowFormatted() {
        const d = new Date();
        const pad = n => String(n).padStart(2, '0');
        return `${pad(d.getDate())}.${pad(d.getMonth() + 1)}.${d.getFullYear()} в ${pad(d.getHours())}:${pad(d.getMinutes())}`;
    }

    function normalizeGaragesOrder() {
        const cleaned = [];
        const seen = new Set();
        garagesOrder.forEach(g => {
            const key = String(g);
            if (Object.prototype.hasOwnProperty.call(garagesMap, key) && !seen.has(key)) {
                cleaned.push(key);
                seen.add(key);
            }
        });
        Object.keys(garagesMap)
            .sort((a, b) => a.localeCompare(b, undefined, { numeric: true }))
            .forEach(g => {
                if (!seen.has(g)) { cleaned.push(g); seen.add(g); }
            });
        garagesOrder = cleaned;
    }

    function setInitialDates() {
        const now = new Date();
        const todayStr = `${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, '0')}-${String(now.getDate()).padStart(2, '0')}`;
        document.getElementById('adminDate').value = todayStr;
        document.getElementById('queueDate').value = todayStr;
    }

    function syncSharedDate(id) {
        const v = document.getElementById(id).value;
        if (!v) return;
        document.getElementById('adminDate').value = v;
        document.getElementById('queueDate').value = v;
    }

    function syncSharedShift(id) {
        const v = document.getElementById(id).value;
        if (!v) return;
        document.getElementById('adminShift').value = v;
        document.getElementById('queueShift').value = v;
    }

    function handleLogoSecretClick() {
        logoClickCount += 1;
        clearTimeout(logoClickTimer);
        logoClickTimer = setTimeout(() => { logoClickCount = 0; }, 2000);
        if (logoClickCount >= 5) {
            logoClickCount = 0;
            clearTimeout(logoClickTimer);
            if (isAdminLoggedIn && currentOperator) enterAdminMode(currentOperator);
            else openAuthModal();
        }
    }

    function goToHomePage() {
        closeAuthModal();
        closeEditModal();
        closeHistoryModal();
        document.getElementById('adminView').classList.add('hidden');
        document.getElementById('driverView').classList.remove('hidden');
        document.getElementById('homeHeaderBtn').classList.add('hidden');

        if (isAdminLoggedIn && currentOperator) {
            const b = document.getElementById('activeOperatorBadge');
            b.textContent = `👤 ${currentOperator}`;
            b.classList.remove('hidden');
            document.getElementById('logoutHeaderBtn').classList.remove('hidden');
        } else {
            document.getElementById('activeOperatorBadge').classList.add('hidden');
            document.getElementById('logoutHeaderBtn').classList.add('hidden');
        }
    }

    function logoutAdmin() {
        isAdminLoggedIn = false;
        currentOperator = null;
        try { sessionStorage.removeItem(SESSION_KEY); } catch (e) {}
        goToHomePage();
    }

    function openAuthModal() {
        if (isAdminLoggedIn && currentOperator) {
            enterAdminMode(currentOperator);
            return;
        }
        document.getElementById('authLogin').value = '';
        document.getElementById('authPassword').value = '';
        if (!adminAccount) {
            document.getElementById('authModalTitle').textContent = 'Создание учётной записи';
            document.getElementById('authModalDesc').textContent = 'Создайте ваш аккаунт диспетчера. После создания регистрация других аккаунтов заблокирована.';
            document.getElementById('authSubmitBtn').textContent = 'Создать и войти';
        } else {
            document.getElementById('authModalTitle').textContent = 'Вход диспетчера';
            document.getElementById('authModalDesc').textContent = 'Введите логин и пароль.';
            document.getElementById('authSubmitBtn').textContent = 'Войти';
        }
        document.getElementById('authModal').classList.remove('hidden');
        setTimeout(() => document.getElementById('authLogin').focus(), 50);
    }

    function closeAuthModal() {
        document.getElementById('authModal').classList.add('hidden');
    }

    async function handleAuth(e) {
        e.preventDefault();
        const login = document.getElementById('authLogin').value.trim();
        const pass = document.getElementById('authPassword').value;
        if (!login || !pass) return;
        const hash = await sha256Hex(pass);

        if (!adminAccount) {
            adminAccount = { login, passHash: hash };
            try { localStorage.setItem('dump_admin_acc_v2', JSON.stringify(adminAccount)); } catch (err) {}
            enterAdminMode(login);
        } else if (login === adminAccount.login && hash === adminAccount.passHash) {
            enterAdminMode(login);
        } else {
            alert('Неверный логин или пароль.');
        }
    }

    function enterAdminMode(login) {
        if (!adminAccount || login !== adminAccount.login) return;
        isAdminLoggedIn = true;
        currentOperator = login;
        try { sessionStorage.setItem(SESSION_KEY, JSON.stringify({ login })); } catch (e) {}
        closeAuthModal();

        const b = document.getElementById('activeOperatorBadge');
        b.textContent = `👤 ${currentOperator}`;
        b.classList.remove('hidden');
        document.getElementById('driverView').classList.add('hidden');
        document.getElementById('adminView').classList.remove('hidden');
        document.getElementById('homeHeaderBtn').classList.remove('hidden');
        document.getElementById('logoutHeaderBtn').classList.remove('hidden');

        switchAdminTab('add');
        switchEntryMode('queue');
    }

    function requireAdminAuth() {
        if (!isAdminLoggedIn || !currentOperator) {
            goToHomePage();
            return false;
        }
        return true;
    }

    function switchEntryMode(mode) {
        if (!requireAdminAuth()) return;
        const isQueue = mode !== 'single';
        document.getElementById('entryQueueMode').classList.toggle('hidden', !isQueue);
        document.getElementById('entrySingleMode').classList.toggle('hidden', isQueue);
        document.getElementById('modeQueueBtn').classList.toggle('active', isQueue);
        document.getElementById('modeSingleBtn').classList.toggle('active', !isQueue);
        if (isQueue) renderQueueEntryTable();
    }

    function switchAdminTab(tab) {
        if (!requireAdminAuth()) return;
        ['add', 'drivers', 'garages', 'history'].forEach(t => {
            document.getElementById(`admin${t[0].toUpperCase() + t.slice(1)}Tab`).classList.add('hidden');
            document.getElementById(`tab${t[0].toUpperCase() + t.slice(1)}Btn`).classList.remove('active');
        });
        document.getElementById(`admin${tab[0].toUpperCase() + tab.slice(1)}Tab`).classList.remove('hidden');
        document.getElementById(`tab${tab[0].toUpperCase() + tab.slice(1)}Btn`).classList.add('active');

        if (tab === 'add') renderQueueEntryTable();
        if (tab === 'drivers') renderDriversBaseTable();
        if (tab === 'garages') renderGaragesBaseTable();
        if (tab === 'history') renderAdminTable();
    }

    function registerDriverInBase(e) {
        e.preventDefault();
        if (!requireAdminAuth()) return;
        const el = document.getElementById('baseDriverTabel');
        enforceDigitsOnly(el);
        const tabel = el.value.trim();
        const name = document.getElementById('baseDriverName').value.trim();
        if (!tabel || !name) return;
        driversMap[tabel] = name;
        saveData();
        el.value = '';
        document.getElementById('baseDriverName').value = '';
        renderDriversBaseTable();
        renderQueueEntryTable();
    }

    function deleteDriverFromBase(tabel) {
        if (!requireAdminAuth()) return;
        if (!confirm(`Удалить водителя №${tabel}?`)) return;
        delete driversMap[tabel];
        saveData();
        renderDriversBaseTable();
        renderQueueEntryTable();
    }

    function renderDriversBaseTable() {
        const tbody = document.getElementById('driversBaseTableBody');
        tbody.innerHTML = '';
        const entries = Object.entries(driversMap).sort((a, b) => a[0].localeCompare(b[0], undefined, { numeric: true }));
        if (!entries.length) {
            tbody.innerHTML = '<tr><td colspan="3" style="color:var(--text-muted);text-align:center;">База водителей пуста</td></tr>';
            return;
        }
        entries.forEach(([tabel, name]) => {
            const tr = document.createElement('tr');
            tr.innerHTML = `<td><strong>№${escapeHtml(tabel)}</strong></td><td>${escapeHtml(name)}</td><td style="text-align:right;"><button class="danger" onclick="deleteDriverFromBase('${escapeHtml(tabel)}')">Удалить</button></td>`;
            tbody.appendChild(tr);
        });
    }

    function registerGarageInBase(e) {
        e.preventDefault();
        if (!requireAdminAuth()) return;
        const el = document.getElementById('baseGarageNumber');
        enforceDigitsOnly(el);
        const garage = el.value.trim();
        const note = document.getElementById('baseGarageNote').value.trim();
        if (!garage) return;
        garagesMap[garage] = note;
        if (!garagesOrder.includes(garage)) garagesOrder.push(garage);
        saveData();
        el.value = '';
        document.getElementById('baseGarageNote').value = '';
        renderGaragesBaseTable();
        renderQueueEntryTable();
    }

    function moveGarageInOrder(garage, dir) {
        if (!requireAdminAuth()) return;
        normalizeGaragesOrder();
        const idx = garagesOrder.indexOf(garage);
        const target = idx + dir;
        if (idx < 0 || target < 0 || target >= garagesOrder.length) return;
        [garagesOrder[idx], garagesOrder[target]] = [garagesOrder[target], garagesOrder[idx]];
        saveData();
        renderGaragesBaseTable();
        renderQueueEntryTable();
    }

    function deleteGarageFromBase(garage) {
        if (!requireAdminAuth()) return;
        if (!confirm(`Удалить самосвал №${garage}?`)) return;
        delete garagesMap[garage];
        garagesOrder = garagesOrder.filter(g => g !== garage);
        saveData();
        renderGaragesBaseTable();
        renderQueueEntryTable();
    }

    function renderGaragesBaseTable() {
        const tbody = document.getElementById('garagesBaseTableBody');
        normalizeGaragesOrder();
        tbody.innerHTML = '';
        if (!garagesOrder.length) {
            tbody.innerHTML = '<tr><td colspan="4" style="color:var(--text-muted);text-align:center;">База самосвалов пуста</td></tr>';
            return;
        }
        garagesOrder.forEach((g, idx) => {
            const tr = document.createElement('tr');
            tr.innerHTML = `
                <td><span class="queue-pos-badge">${idx + 1}</span></td>
                <td><span class="garage-tag">№${escapeHtml(g)}</span></td>
                <td>${escapeHtml(garagesMap[g] || '—')}</td>
                <td style="text-align:right;">
                    <button class="order-btn" onclick="moveGarageInOrder('${escapeHtml(g)}', -1)">↑</button>
                    <button class="order-btn" onclick="moveGarageInOrder('${escapeHtml(g)}', 1)">↓</button>
                    <button class="danger" onclick="deleteGarageFromBase('${escapeHtml(g)}')">Удалить</button>
                </td>
            `;
            tbody.appendChild(tr);
        });
    }

    function renderQueueEntryTable() {
        const tbody = document.getElementById('queueEntryTableBody');
        normalizeGaragesOrder();
        document.getElementById('queueGaragesCount').textContent = garagesOrder.length;
        tbody.innerHTML = '';
        if (!garagesOrder.length) {
            tbody.innerHTML = '<tr><td colspan="5" style="color:var(--text-muted);text-align:center;">Добавьте самосвалы во вкладке «База самосвалов»</td></tr>';
            updateQueueStats();
            return;
        }
        garagesOrder.forEach((g, idx) => {
            if (!queueDrafts[g]) queueDrafts[g] = { tabel: '', trips: '' };
            const d = queueDrafts[g];
            const driverName = d.tabel && driversMap[d.tabel] ? driversMap[d.tabel] : '';
            const tr = document.createElement('tr');
            tr.innerHTML = `
                <td><span class="queue-pos-badge">${idx + 1}</span></td>
                <td><span class="garage-tag">№${escapeHtml(g)}</span></td>
                <td><input type="text" inputmode="numeric" class="compact-input" value="${escapeHtml(d.tabel)}" oninput="enforceDigitsOnly(this); onQueueDraftChange('${escapeHtml(g)}', 'tabel', this.value, ${idx})"></td>
                <td><input type="text" readonly tabindex="-1" class="compact-input" id="qDriver_${idx}" value="${escapeHtml(driverName)}"></td>
                <td><input type="number" min="1" max="100" class="compact-input" value="${escapeHtml(d.trips)}" oninput="onQueueDraftChange('${escapeHtml(g)}', 'trips', this.value, ${idx})"></td>
            `;
            tbody.appendChild(tr);
        });
        updateQueueStats();
    }

    function onQueueDraftChange(garage, field, val, idx) {
        if (!queueDrafts[garage]) queueDrafts[garage] = { tabel: '', trips: '' };
        queueDrafts[garage][field] = val.trim();
        const driverInput = document.getElementById(`qDriver_${idx}`);
        if (driverInput) {
            const t = queueDrafts[garage].tabel;
            driverInput.value = t && driversMap[t] ? driversMap[t] : '';
        }
        updateQueueStats();
    }

    function updateQueueStats() {
        let sum = 0;
        garagesOrder.forEach(g => {
            const n = parseInt(queueDrafts[g]?.trips, 10);
            if (!isNaN(n) && n > 0) sum += n;
        });
        document.getElementById('queueTripsSum').textContent = sum;
    }

    function clearQueueInputsOnly() {
        garagesOrder.forEach(g => { queueDrafts[g] = { tabel: '', trips: '' }; });
        renderQueueEntryTable();
    }

    function saveQueueTrips() {
        if (!requireAdminAuth()) return;
        const date = document.getElementById('queueDate').value;
        const shift = document.getElementById('queueShift').value;
        const toast = document.getElementById('saveToast');
        const errBox = document.getElementById('duplicateErrorAlert');
        toast.classList.add('hidden');
        errBox.classList.add('hidden');

        if (!date) return alert('Выберите дату');
        const rows = [];
        const errs = [];

        garagesOrder.forEach(g => {
            const d = queueDrafts[g] || { tabel: '', trips: '' };
            const t = (d.tabel || '').replace(/\D+/g, '');
            const trips = parseInt(d.trips, 10);
            if (!t && !d.trips) return;
            if (!driversMap[t]) return errs.push(`Гар. №${g}: табель №${t || '—'} не найден в базе водителей`);
            if (isNaN(trips) || trips < 1 || trips > 100) return errs.push(`Гар. №${g}: укажите рейсы (1–100)`);
            rows.push({ garage: g, tabel: t, trips });
        });

        if (errs.length) {
            errBox.textContent = '❌ ' + errs.join('\n');
            errBox.classList.remove('hidden');
            return;
        }
        if (!rows.length) return alert('Заполните хотя бы одну строку');

        const now = getNowFormatted();
        rows.forEach(r => {
            tripsLog.unshift({
                id: Date.now() + Math.floor(Math.random() * 10000),
                tabel: r.tabel,
                garage: r.garage,
                date,
                shift,
                trips: r.trips,
                createdBy: currentOperator,
                createdAt: now,
                isEdited: false,
                history: [{ action: 'Создано', user: currentOperator, at: now, summary: `Рейсов: ${r.trips}, ${shift}, ${formatDateRu(date)}` }]
            });
            queueDrafts[r.garage] = { tabel: '', trips: '' };
        });

        saveData();
        renderQueueEntryTable();
        toast.textContent = `✓ Сохранено записей: ${rows.length}`;
        toast.classList.remove('hidden');
    }

    function autoFillDriverName() {
        const t = document.getElementById('adminTabel').value.trim();
        const nameEl = document.getElementById('adminFullName');
        const st = document.getElementById('autoFillStatus');
        if (!t) { nameEl.value = ''; st.textContent = ''; return; }
        if (driversMap[t]) {
            nameEl.value = driversMap[t];
            st.className = 'hint';
            st.textContent = '✓ Найден в базе';
        } else {
            nameEl.value = '';
            st.className = 'hint-error';
            st.textContent = '✕ Нет в базе водителей';
        }
    }

    function autoFillGarageInfo() {
        const g = document.getElementById('adminGarage').value.trim();
        const st = document.getElementById('garageFillStatus');
        if (!g) { st.textContent = ''; return; }
        if (Object.prototype.hasOwnProperty.call(garagesMap, g)) {
            st.className = 'hint';
            st.textContent = '✓ Самосвал найден в базе';
        } else {
            st.className = 'hint-error';
            st.textContent = '✕ Нет в базе самосвалов';
        }
    }

    function addTripRecord(e) {
        e.preventDefault();
        if (!requireAdminAuth()) return;
        const tabelEl = document.getElementById('adminTabel');
        const garageEl = document.getElementById('adminGarage');
        enforceDigitsOnly(tabelEl);
        enforceDigitsOnly(garageEl);

        const tabel = tabelEl.value.trim();
        const garage = garageEl.value.trim();
        const date = document.getElementById('adminDate').value;
        const shift = document.getElementById('adminShift').value;
        const trips = parseInt(document.getElementById('adminTrips').value, 10);

        if (!driversMap[tabel]) return alert('Табельный номер не найден в базе водителей');
        if (!Object.prototype.hasOwnProperty.call(garagesMap, garage)) return alert('Гаражный номер не найден в базе самосвалов');

        const now = getNowFormatted();
        tripsLog.unshift({
            id: Date.now(),
            tabel,
            garage,
            date,
            shift,
            trips,
            createdBy: currentOperator,
            createdAt: now,
            isEdited: false,
            history: [{ action: 'Создано', user: currentOperator, at: now, summary: `Рейсов: ${trips}, ${shift}, ${formatDateRu(date)}` }]
        });
        saveData();

        tabelEl.value = '';
        document.getElementById('adminFullName').value = '';
        garageEl.value = '';
        document.getElementById('adminTrips').value = '';
        document.getElementById('autoFillStatus').textContent = '';
        document.getElementById('garageFillStatus').textContent = '';

        const toast = document.getElementById('saveToast');
        toast.textContent = `✓ Запись добавлена (${formatDateRu(date)}, ${shift}, рейсов: ${trips})`;
        toast.classList.remove('hidden');
    }

    function promptEditTripModal(id) {
        if (!requireAdminAuth()) return;
        const item = tripsLog.find(r => r.id === id);
        if (!item) return;
        document.getElementById('editTripId').value = item.id;
        document.getElementById('editTripTabel').value = item.tabel;
        document.getElementById('editTripGarage').value = item.garage || '';
        document.getElementById('editTripDate').value = item.date;
        document.getElementById('editTripShift').value = item.shift;
        document.getElementById('editTripTrips').value = item.trips;
        document.getElementById('editTripModal').classList.remove('hidden');
    }

    function closeEditModal() {
        document.getElementById('editTripModal').classList.add('hidden');
    }

    function saveEditedTrip(e) {
        e.preventDefault();
        if (!requireAdminAuth()) return;
        const id = Number(document.getElementById('editTripId').value);
        const item = tripsLog.find(r => r.id === id);
        if (!item) return;

        const newTabel = document.getElementById('editTripTabel').value.trim();
        const newGarage = document.getElementById('editTripGarage').value.trim();
        const newDate = document.getElementById('editTripDate').value;
        const newShift = document.getElementById('editTripShift').value;
        const newTrips = parseInt(document.getElementById('editTripTrips').value, 10);

        if (!driversMap[newTabel]) return alert('Табельный номер не найден в базе водителей');
        if (!Object.prototype.hasOwnProperty.call(garagesMap, newGarage)) return alert('Гаражный номер не найден в базе самосвалов');

        const now = getNowFormatted();
        item.tabel = newTabel;
        item.garage = newGarage;
        item.date = newDate;
        item.shift = newShift;
        item.trips = newTrips;
        item.isEdited = true;
        item.updatedBy = currentOperator;
        item.updatedAt = now;
        item.history = item.history || [];
        item.history.unshift({ action: 'Изменено', user: currentOperator, at: now, summary: `Рейсов: ${newTrips}, ${newShift}, ${formatDateRu(newDate)}, гар. №${newGarage}, таб. №${newTabel}` });

        saveData();
        closeEditModal();
        renderAdminTable();
    }

    function openHistoryModal(id) {
        if (!requireAdminAuth()) return;
        const item = tripsLog.find(r => r.id === id);
        if (!item) return;
        const hist = item.history && item.history.length ? item.history : [{ action: 'Запись', user: item.createdBy || 'Диспетчер', at: item.createdAt || '', summary: `Рейсов: ${item.trips}` }];
        document.getElementById('historyModalContent').innerHTML = hist.map(h => `
            <div class="audit-item">
                <div><strong>${escapeHtml(h.action)}</strong> — ${escapeHtml(h.at)}</div>
                <div>Кем: <strong>${escapeHtml(h.user)}</strong></div>
                <div style="color:var(--text-muted);">${escapeHtml(h.summary)}</div>
            </div>
        `).join('');
        document.getElementById('historyModal').classList.remove('hidden');
    }

    function closeHistoryModal() {
        document.getElementById('historyModal').classList.add('hidden');
    }

    function deleteTrip(id) {
        if (!requireAdminAuth()) return;
        if (!confirm('Удалить запись?')) return;
        tripsLog = tripsLog.filter(r => r.id !== id);
        saveData();
        renderAdminTable();
    }

    function renderAdminTable() {
        const tbody = document.getElementById('adminTripsTableBody');
        const fTabel = document.getElementById('adminFilterTabel').value.toLowerCase().trim();
        const fGarage = document.getElementById('adminFilterGarage').value.trim();
        const fDate = document.getElementById('adminFilterDate').value;
        const fShift = document.getElementById('adminFilterShift').value;

        const list = tripsLog.filter(item => {
            const name = (driversMap[item.tabel] || '').toLowerCase();
            const okT = !fTabel || item.tabel.toLowerCase().includes(fTabel) || name.includes(fTabel);
            const okG = !fGarage || String(item.garage || '') === fGarage || normalizeCode(item.garage) === normalizeCode(fGarage);
            const okD = !fDate || item.date === fDate;
            const okS = fShift === 'all' || item.shift === fShift;
            return okT && okG && okD && okS;
        });

        tbody.innerHTML = '';
        let sum = 0;
        if (!list.length) {
            tbody.innerHTML = '<tr><td colspan="4" style="color:var(--text-muted);text-align:center;">Записей нет</td></tr>';
        } else {
            list.forEach(item => {
                sum += Number(item.trips) || 0;
                const tr = document.createElement('tr');
                tr.innerHTML = `
                    <td>${formatDateRu(item.date)}<br><span class="${item.shift === 'День' ? 'shift-day' : 'shift-night'}">${escapeHtml(item.shift)}</span></td>
                    <td><span class="garage-tag">№${escapeHtml(item.garage || '—')}</span><div>№${escapeHtml(item.tabel)} — ${escapeHtml(driversMap[item.tabel] || '—')}</div></td>
                    <td><strong>${item.trips}</strong>${item.isEdited ? '<div><span class="edited-badge">Изменено</span></div>' : ''}</td>
                    <td style="text-align:right;">
                        <button class="edit-btn" onclick="promptEditTripModal(${item.id})">Изменить</button>
                        <button class="history-btn" onclick="openHistoryModal(${item.id})">История</button>
                        <button class="danger" onclick="deleteTrip(${item.id})">Удалить</button>
                    </td>
                `;
                tbody.appendChild(tr);
            });
        }
        document.getElementById('adminFilteredCount').textContent = list.length;
        document.getElementById('adminFilteredTripsSum').textContent = sum;
    }

    function hideDriverSearchAlert() {
        document.getElementById('driverSearchAlert').classList.add('hidden');
    }

    function searchDriverTrips() {
        hideDriverSearchAlert();
        const tEl = document.getElementById('searchTabelInput');
        const gEl = document.getElementById('searchGarageInput');
        enforceDigitsOnly(tEl);
        enforceDigitsOnly(gEl);

        const tabel = tEl.value.trim();
        const garage = gEl.value.trim();
        if (!tabel && !garage) {
            const alertBox = document.getElementById('driverSearchAlert');
            alertBox.textContent = 'Введите табельный номер или гаражный номер самосвала.';
            alertBox.classList.remove('hidden');
            return;
        }

        currentSearch = { tabel, garage };
        const driverName = driversMap[tabel] || '';
        const parts = [];
        if (tabel) parts.push(driverName ? `${driverName} (Таб. №${tabel})` : `Таб. №${tabel}`);
        if (garage) parts.push(`Гар. №${garage}`);

        document.getElementById('foundDriverSummary').textContent = parts.join(' • ');
        document.getElementById('foundSearchParams').textContent = [tabel ? `Табель: ${tabel}` : '', garage ? `Гараж: ${garage}` : ''].filter(Boolean).join(' • ');
        document.getElementById('driverResultsSection').classList.remove('hidden');
        renderDriverTable();
    }

    function resetFilters() {
        document.getElementById('filterDate').value = '';
        document.getElementById('filterShift').value = 'all';
        renderDriverTable();
    }

    function renderDriverTable() {
        const { tabel, garage } = currentSearch;
        if (!tabel && !garage) return;
        const normT = normalizeCode(tabel);
        const normG = normalizeCode(garage);
        const fDate = document.getElementById('filterDate').value;
        const fShift = document.getElementById('filterShift').value;

        const rows = tripsLog.filter(item => {
            const okT = !tabel || item.tabel === tabel || (normT && normalizeCode(item.tabel) === normT);
            const okG = !garage || (item.garage || '') === garage || (normG && normalizeCode(item.garage) === normG);
            const okD = !fDate || item.date === fDate;
            const okS = fShift === 'all' || item.shift === fShift;
            return okT && okG && okD && okS;
        });

        const tbody = document.getElementById('driverTripsTableBody');
        tbody.innerHTML = '';
        let totalTrips = 0;

        if (!rows.length) {
            tbody.innerHTML = '<tr><td colspan="5" style="color:var(--text-muted);text-align:center;">Рейсов не найдено</td></tr>';
        } else {
            rows.forEach(r => {
                totalTrips += Number(r.trips) || 0;
                const tr = document.createElement('tr');
                tr.innerHTML = `
                    <td>${formatDateRu(r.date)}${r.isEdited ? '<div><span class="edited-badge">Изменено</span></div>' : ''}</td>
                    <td class="${r.shift === 'День' ? 'shift-day' : 'shift-night'}">${r.shift === 'День' ? '☀️ День' : '🌙 Ночь'}</td>
                    <td><span class="garage-tag">№${escapeHtml(r.garage || '—')}</span></td>
                    <td>${escapeHtml(driversMap[r.tabel] || 'Водитель')} <span style="color:var(--text-muted);">(№${escapeHtml(r.tabel)})</span></td>
                    <td><strong>${r.trips}</strong></td>
                `;
                tbody.appendChild(tr);
            });
        }
        document.getElementById('totalShiftsCount').textContent = rows.length;
        document.getElementById('totalTripsSum').textContent = totalTrips;
    }

    normalizeGaragesOrder();
    setInitialDates();
    goToHomePage();
    pullFromCloud();

    const params = new URLSearchParams(window.location.search);
    if (params.has('admin') || window.location.hash === '#admin') {
        openAuthModal();
    }
</script>

<script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.0/firebase-app.js";
    import { getAnalytics } from "https://www.gstatic.com/firebasejs/11.6.0/firebase-analytics.js";

    const firebaseConfig = {
        apiKey: "AIzaSyDeRip-U4mR9A8u1SS9TJWngKaJUp0nk28",
        authDomain: "turbayreys.firebaseapp.com",
        databaseURL: "https://turbayreys-default-rtdb.asia-southeast1.firebasedatabase.app",
        projectId: "turbayreys",
        storageBucket: "turbayreys.firebasestorage.app",
        messagingSenderId: "539970354149",
        appId: "1:539970354149:web:bf08aff59b62c586048d0c",
        measurementId: "G-RRFVVN3KVY"
    };

    const app = initializeApp(firebaseConfig);
    try {
        getAnalytics(app);
    } catch (e) {
        // Аналитика может не запуститься на локальном адресе — это нормально
    }
</script>
</body>
</html>
