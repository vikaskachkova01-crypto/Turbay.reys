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
            cursor: pointer;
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
            .filter-grid {
                grid-template-columns: 1fr 1fr;
            }
        }

        @media (max-width: 600px) {
            .row, .row-3, .filter-grid {
                grid-template-columns: 1fr;
            }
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

        button:hover {
            background-color: var(--primary-hover);
        }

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

        button.order-btn:hover {
            border-color: var(--primary);
            color: var(--primary);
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

        .inline-confirm-box {
            margin-top: 6px;
            padding: 8px 10px;
            border-radius: 8px;
            background: rgba(15, 23, 42, 0.88);
            border: 1px solid var(--border);
            display: flex;
            align-items: center;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 8px;
            text-align: left;
            font-size: 0.8rem;
        }

        .inline-confirm-box.confirm-delete {
            border-color: rgba(239, 68, 68, 0.65);
            background: rgba(239, 68, 68, 0.1);
        }

        .inline-confirm-box.confirm-edit {
            border-color: rgba(59, 130, 246, 0.65);
            background: rgba(59, 130, 246, 0.1);
        }

        .inline-confirm-text {
            color: var(--text);
            font-weight: 600;
            line-height: 1.3;
        }

        .inline-confirm-actions {
            display: flex;
            gap: 6px;
            flex-wrap: wrap;
        }

        button.confirm-yes-delete {
            background-color: var(--danger);
            color: #fff;
            padding: 5px 10px;
            font-size: 0.78rem;
            width: auto;
            border-radius: 6px;
        }

        button.confirm-yes-edit {
            background-color: var(--info);
            color: #fff;
            padding: 5px 10px;
            font-size: 0.78rem;
            width: auto;
            border-radius: 6px;
        }

        button.confirm-cancel-btn {
            background-color: transparent;
            color: var(--text-muted);
            border: 1px solid var(--border);
            padding: 5px 10px;
            font-size: 0.78rem;
            width: auto;
            border-radius: 6px;
        }

        button.confirm-cancel-btn:hover {
            color: var(--text);
            border-color: var(--text-muted);
        }

        .form-actions {
            display: grid;
            grid-template-columns: 2fr 1fr;
            gap: 10px;
        }

        @media (max-width: 500px) {
            .form-actions {
                grid-template-columns: 1fr;
            }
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

        @media (max-width: 720px) {
            .queue-toolbar {
                grid-template-columns: 1fr;
            }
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

        /* Подсветка активной строки при работе и записи */
        #queueEntryTableBody tr {
            transition: background-color 0.18s ease, box-shadow 0.18s ease;
        }

        #queueEntryTableBody tr.queue-row-active {
            background-color: rgba(234, 179, 8, 0.18) !important;
            box-shadow: inset 4px 0 0 var(--primary), inset 0 1px 0 rgba(234, 179, 8, 0.55), inset 0 -1px 0 rgba(234, 179, 8, 0.55);
        }

        #queueEntryTableBody tr.queue-row-active td {
            border-bottom-color: rgba(234, 179, 8, 0.65);
        }

        #queueEntryTableBody tr.queue-row-active .queue-pos-badge {
            background-color: var(--primary);
            color: #000;
        }

        #queueEntryTableBody tr.queue-row-active .garage-tag {
            background-color: rgba(234, 179, 8, 0.28);
            border-color: var(--primary);
            color: #fef08a;
        }

        #queueEntryTableBody tr.queue-row-active input:not([readonly]) {
            border-color: var(--primary);
            background-color: #0b1220;
        }

        /* Живая строчка-превью текущей записи в ручном режиме */
        .single-active-banner {
            background: rgba(15, 23, 42, 0.75);
            border: 1px solid var(--border);
            border-radius: 10px;
            padding: 12px 14px;
            margin-bottom: 16px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 10px;
            transition: background-color 0.18s ease, border-color 0.18s ease, box-shadow 0.18s ease;
        }

        .single-active-banner.is-working {
            background: rgba(234, 179, 8, 0.16);
            border-color: var(--primary);
            box-shadow: inset 4px 0 0 var(--primary);
        }

        .single-active-banner-label {
            font-size: 0.76rem;
            text-transform: uppercase;
            letter-spacing: 0.04em;
            color: var(--primary);
            font-weight: 800;
            margin-bottom: 4px;
        }

        .single-active-banner-row {
            display: flex;
            align-items: center;
            flex-wrap: wrap;
            gap: 10px;
            font-size: 0.95rem;
            font-weight: 600;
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

        .shift-day {
            color: #fbbf24;
            font-weight: 600;
        }

        .shift-night {
            color: #60a5fa;
            font-weight: 600;
        }

        /* Увеличенный и более заметный гаражный номер */
        .garage-tag {
            display: inline-block;
            background: rgba(234, 179, 8, 0.14);
            border: 1px solid rgba(234, 179, 8, 0.45);
            color: #fde047;
            padding: 4px 11px;
            border-radius: 8px;
            font-size: 1.08rem;
            font-weight: 800;
            letter-spacing: 0.02em;
            line-height: 1.25;
        }

        .garage-tag-lg {
            font-size: 1.22rem;
            padding: 5px 13px;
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

        .status-answered {
            display: inline-block;
            background: rgba(34, 197, 94, 0.15);
            border: 1px solid rgba(34, 197, 94, 0.45);
            color: var(--success);
            padding: 2px 8px;
            border-radius: 6px;
            font-size: 0.76rem;
            font-weight: 700;
        }

        .status-pending {
            display: inline-block;
            background: rgba(245, 158, 11, 0.15);
            border: 1px solid rgba(245, 158, 11, 0.45);
            color: var(--warning);
            padding: 2px 8px;
            border-radius: 6px;
            font-size: 0.76rem;
            font-weight: 700;
        }

        .question-card {
            background: var(--bg);
            border: 1px solid var(--border);
            border-radius: 10px;
            padding: 15px;
            margin-bottom: 12px;
        }

        .question-header {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            gap: 10px;
            flex-wrap: wrap;
            margin-bottom: 8px;
        }

        .question-text {
            font-size: 0.95rem;
            color: var(--text);
            margin-bottom: 10px;
            white-space: pre-wrap;
        }

        .answer-box {
            background: rgba(34, 197, 94, 0.08);
            border-left: 3px solid var(--success);
            padding: 10px 12px;
            border-radius: 6px;
            margin-top: 8px;
            font-size: 0.9rem;
        }

        .answer-box-meta {
            font-size: 0.78rem;
            color: var(--success);
            font-weight: 600;
            margin-bottom: 4px;
        }

        .audit-meta {
            font-size: 0.78rem;
            color: var(--text-muted);
            margin-top: 4px;
            line-height: 1.35;
        }

        .audit-item {
            background: var(--bg);
            border: 1px solid var(--border);
            border-radius: 8px;
            padding: 10px 12px;
            margin-bottom: 10px;
            font-size: 0.85rem;
        }

        .audit-item strong {
            color: var(--primary);
        }

        .hidden {
            display: none !important;
        }

        .hint {
            font-size: 0.8rem;
            color: var(--success);
            margin-top: 4px;
        }

        .hint-warn {
            font-size: 0.8rem;
            color: var(--warning);
            margin-top: 4px;
        }

        .hint-error {
            font-size: 0.8rem;
            color: #fca5a5;
            margin-top: 4px;
            font-weight: 600;
        }

        .tabs {
            display: grid;
            grid-template-columns: repeat(5, 1fr);
            gap: 8px;
            margin-bottom: 20px;
        }

        @media (max-width: 820px) {
            .tabs {
                grid-template-columns: repeat(3, 1fr);
            }
        }

        @media (max-width: 550px) {
            .tabs {
                grid-template-columns: 1fr;
            }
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
    </style>
</head>
<body>

<header>
    <div class="logo" onclick="goToHomePage()">🚛 УЧЁТ РЕЙСОВ</div>
    <div class="header-right">
        <span id="activeOperatorBadge" class="user-pill hidden"></span>
        <button id="homeHeaderBtn" class="secondary hidden" onclick="goToHomePage()">На главную</button>
        <button id="authHeaderBtn" class="secondary" onclick="openAuthModal()">Вход диспетчера</button>
    </div>
</header>

<div class="container">

    <!-- ==================== ГЛАВНАЯ СТРАНИЦА (ВОДИТЕЛЬ) ==================== -->
    <div id="driverView">
        <!-- Поиск рейсов -->
        <div class="card">
            <h2>Проверка рейсов</h2>
            <p style="font-size: 0.85rem; color: var(--text-muted); margin-bottom: 15px;">
                Введите табельный номер, гаражный номер самосвала или оба номера сразу.
            </p>
            <div class="row" style="margin-bottom: 12px;">
                <div class="form-group" style="margin-bottom:0;">
                    <label>Табельный номер (только цифры)</label>
                    <input type="text" inputmode="numeric" pattern="[0-9]*" id="searchTabelInput" placeholder="Например: 1045" oninput="enforceDigitsOnly(this)">
                </div>
                <div class="form-group" style="margin-bottom:0;">
                    <label>Гаражный номер самосвала (только цифры)</label>
                    <input type="text" inputmode="numeric" pattern="[0-9]*" id="searchGarageInput" placeholder="Например: 052" oninput="enforceDigitsOnly(this)">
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

        <!-- Вопрос диспетчеру (без регистрации) -->
        <div class="card">
            <h2>💬 Задать вопрос диспетчеру</h2>
            <p style="font-size: 0.85rem; color: var(--text-muted); margin-bottom: 15px;">
                Регистрация не требуется — просто укажите ваш табельный номер и напишите вопрос. Ответ диспетчера появится здесь же по вашему табельному номеру.
            </p>

            <div id="driverQuestionToast" class="save-toast hidden"></div>

            <form onsubmit="submitDriverQuestion(event)">
                <div class="form-group">
                    <label>Ваш табельный номер (только цифры) *</label>
                    <input type="text" inputmode="numeric" pattern="[0-9]*" id="questionTabelInput" required placeholder="Например: 1045" oninput="enforceDigitsOnly(this); checkDriverQuestionsByTabel();">
                </div>
                <div class="form-group">
                    <label>Ваш вопрос *</label>
                    <textarea id="questionTextInput" required placeholder="Напишите ваш вопрос по рейсам, смене или дате..."></textarea>
                </div>
                <button type="submit">Отправить вопрос</button>
            </form>

            <div id="driverQuestionsListWrapper" class="hidden" style="margin-top: 22px; padding-top: 18px; border-top: 1px solid var(--border);">
                <h3 style="font-size: 1rem; margin-bottom: 12px; color: var(--primary);">Ваши вопросы и ответы диспетчера</h3>
                <div id="driverQuestionsList"></div>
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
            <button class="tab-btn" id="tabQuestionsBtn" onclick="switchAdminTab('questions')">💬 Вопросы <span id="unansweredBadge"></span></button>
        </div>

        <!-- ВКЛАДКА 1: Внесение рейсов -->
        <div id="adminAddTab" class="card">
            <h2>Внесение рейсов за смену</h2>

            <div class="mode-switch">
                <button type="button" id="modeQueueBtn" class="mode-btn active" onclick="switchEntryMode('queue')">⚡ По списку самосвалов</button>
                <button type="button" id="modeSingleBtn" class="mode-btn" onclick="switchEntryMode('single')">✍️ По одному (ручной)</button>
            </div>

            <div id="saveToast" class="save-toast hidden"></div>
            <div id="duplicateErrorAlert" class="error-alert hidden"></div>

            <!-- РЕЖИМ 1: СПИСОК САМОСВАЛОВ ПО ОЧЕРЁДНОСТИ -->
            <div id="entryQueueMode">
                <p style="font-size: 0.84rem; color: var(--text-muted); margin-bottom: 14px;">
                    Выберите дату и смену, затем вводите <strong>табель</strong> и <strong>рейсы</strong> прямо по списку самосвалов. Строка, с которой вы сейчас работаете, полностью подсвечивается.
                </p>

                <div class="queue-toolbar">
                    <div class="form-group" style="margin-bottom:0;">
                        <label>Дата смены *</label>
                        <input type="date" id="queueDate" onchange="syncSharedDate('queueDate'); hideFormMessages();">
                    </div>
                    <div class="form-group" style="margin-bottom:0;">
                        <label>Смена *</label>
                        <select id="queueShift" onchange="syncSharedShift('queueShift'); hideFormMessages();">
                            <option value="День">☀️ День</option>
                            <option value="Ночь">🌙 Ночь</option>
                        </select>
                    </div>
                    <div style="display:flex; gap:8px; flex-wrap:wrap;">
                        <button type="button" class="secondary" onclick="clearQueueInputsOnly()">Очистить поля</button>
                        <button type="button" class="secondary" onclick="switchAdminTab('garages')">🚜 База самосвалов</button>
                    </div>
                </div>

                <div class="stats-bar">
                    <span>Самосвалов в очереди: <strong id="queueGaragesCount">0</strong></span>
                    <span>Заполнено строк: <strong id="queueFilledCount">0</strong></span>
                    <span>Рейсов к записи: <strong id="queueTripsSum">0</strong></span>
                </div>

                <div style="overflow-x: auto;">
                    <table>
                        <thead>
                            <tr>
                                <th style="width:54px;">№</th>
                                <th>Самосвал</th>
                                <th style="width:140px;">Табель (цифры)</th>
                                <th>Водитель (из базы)</th>
                                <th style="width:120px;">Рейсов</th>
                            </tr>
                        </thead>
                        <tbody id="queueEntryTableBody"></tbody>
                    </table>
                </div>

                <div class="form-actions" style="margin-top: 16px;">
                    <button type="button" onclick="saveQueueTrips()">Сохранить заполненные рейсы</button>
                    <button type="button" class="secondary" style="width:100%;" onclick="clearQueueInputsOnly()">Очистить строки</button>
                </div>
            </div>

            <!-- РЕЖИМ 2: ПО ОДНОМУ (РУЧНОЙ) -->
            <div id="entrySingleMode" class="hidden">
                <p style="font-size: 0.84rem; color: var(--text-muted); margin-bottom: 12px;">
                    Порядок перехода: <strong>Табель</strong> (из «Базы водителей») → <strong>Гаражный №</strong> (из «Базы самосвалов») → <strong>Рейсы</strong> → <strong>Дата и Смена</strong>. Фамилия подставляется из базы водителей и не меняется при регистрации рейсов. Выбранная дата сохраняется.
                </p>

                <!-- Подсвеченная строчка текущей записи -->
                <div id="singleActiveBanner" class="single-active-banner">
                    <div style="width: 100%;">
                        <div class="single-active-banner-label">Строчка текущей записи</div>
                        <div id="singleActiveBannerRow" class="single-active-banner-row"></div>
                    </div>
                </div>

                <form onsubmit="addTripRecord(event)"
                      onfocusin="setSingleFormWorking(true)"
                      onfocusout="handleSingleFormFocusOut(event)">
                    <div class="row">
                        <div class="form-group">
                            <label>1. Табельный номер (только цифры, из базы водителей) *</label>
                            <input type="text" inputmode="numeric" pattern="[0-9]*" id="adminTabel" required placeholder="Введите табель"
                                   oninput="enforceDigitsOnly(this); autoFillDriverName(); hideFormMessages(); updateSingleActiveBanner();"
                                   onkeydown="handleTabelEnterNext(event)"
                                   onblur="validateTabelBeforeNext(false)">
                            <div id="autoFillStatus" class="hint"></div>
                        </div>
                        <div class="form-group">
                            <label>Фамилия Имя водителя (из базы водителей)</label>
                            <input type="text" id="adminFullName" readonly tabindex="-1" placeholder="Подставится после ввода табеля">
                        </div>
                    </div>

                    <div class="form-group">
                        <label>2. Гаражный номер самосвала (только цифры, из базы самосвалов) *</label>
                        <input type="text" inputmode="numeric" pattern="[0-9]*" id="adminGarage" required placeholder="Например: 052"
                               oninput="enforceDigitsOnly(this); autoFillGarageInfo(); hideFormMessages(); updateSingleActiveBanner();"
                               onkeydown="handleGarageEnterNext(event)"
                               onblur="validateGarageBeforeNext(false)">
                        <div id="garageFillStatus" class="hint"></div>
                    </div>

                    <div class="form-group">
                        <label>3. Количество выполненных рейсов *</label>
                        <input type="number" id="adminTrips" min="1" max="100" required placeholder="Например: 12"
                               oninput="hideFormMessages(); updateSingleActiveBanner();"
                               onkeydown="handleTripsEnterNext(event)">
                    </div>

                    <div class="row">
                        <div class="form-group">
                            <label>4. Дата *</label>
                            <input type="date" id="adminDate" required
                                   onchange="syncSharedDate('adminDate'); hideFormMessages(); updateSingleActiveBanner();"
                                   onkeydown="handleFieldEnterNext(event, 'adminShift')">
                        </div>
                        <div class="form-group">
                            <label>5. Смена *</label>
                            <select id="adminShift" required onchange="syncSharedShift('adminShift'); hideFormMessages(); updateSingleActiveBanner();">
                                <option value="День">☀️ День</option>
                                <option value="Ночь">🌙 Ночь</option>
                            </select>
                        </div>
                    </div>

                    <div class="form-actions">
                        <button type="submit">Сохранить рейсы</button>
                        <button type="button" class="secondary" style="width:100%;" onclick="clearAddTripForm()">С чистого листа</button>
                    </div>
                </form>
            </div>
        </div>

        <!-- ВКЛАДКА 2: Отдельная база водителей (Табель -> ФИО) -->
        <div id="adminDriversTab" class="card hidden">
            <h2>Регистрация и база водителей</h2>
            <form onsubmit="registerDriverInBase(event)" style="margin-bottom: 20px; padding-bottom: 20px; border-bottom: 1px solid var(--border);">
                <div class="row-3">
                    <div class="form-group" style="margin-bottom:0;">
                        <label>Табельный № (только цифры) *</label>
                        <input type="text" inputmode="numeric" pattern="[0-9]*" id="baseDriverTabel" required placeholder="1045" oninput="enforceDigitsOnly(this)">
                    </div>
                    <div class="form-group" style="margin-bottom:0;">
                        <label>Фамилия Имя *</label>
                        <input type="text" id="baseDriverName" required placeholder="Петров Алексей">
                    </div>
                    <button type="submit">Добавить в базу</button>
                </div>
            </form>

            <div class="stats-bar">
                <span>Всего водителей в базе: <strong id="driversTotalCount">0</strong></span>
            </div>

            <div class="form-group">
                <input type="text" id="searchBaseInput" placeholder="Поиск водителя по табелю или фамилии..." oninput="renderDriversBaseTable()">
            </div>

            <div style="overflow-x: auto;">
                <table>
                    <thead>
                        <tr>
                            <th>Табель №</th>
                            <th>Фамилия Имя</th>
                            <th style="text-align:right;">Действия</th>
                        </tr>
                    </thead>
                    <tbody id="driversBaseTableBody"></tbody>
                </table>
            </div>
        </div>

        <!-- ВКЛАДКА 3: База самосвалов, очерёдность и перерегистрация -->
        <div id="adminGaragesTab" class="card hidden">
            <h2>База самосвалов и очерёдность списка</h2>
            <p style="font-size: 0.84rem; color: var(--text-muted); margin-bottom: 15px;">
                Добавляйте самосвалы, меняйте их порядок в списке (<strong>↑ / ↓</strong>), изменяйте модель или <strong>перерегистрируйте</strong> гаражный номер на другой номер или машину.
            </p>

            <form onsubmit="registerGarageInBase(event)" style="margin-bottom: 20px; padding-bottom: 20px; border-bottom: 1px solid var(--border);">
                <div class="row-3">
                    <div class="form-group" style="margin-bottom:0;">
                        <label>Гаражный № (только цифры) *</label>
                        <input type="text" inputmode="numeric" pattern="[0-9]*" id="baseGarageNumber" required placeholder="052" oninput="enforceDigitsOnly(this)">
                    </div>
                    <div class="form-group" style="margin-bottom:0;">
                        <label>Модель / Примечание (необязательно)</label>
                        <input type="text" id="baseGarageNote" placeholder="Например: КАМАЗ-6520">
                    </div>
                    <button type="submit">Добавить самосвал</button>
                </div>
            </form>

            <div class="stats-bar">
                <span>Всего самосвалов в базе: <strong id="garagesTotalCount">0</strong></span>
            </div>

            <div class="form-group">
                <input type="text" id="searchGarageBaseInput" placeholder="Поиск по гаражному номеру или модели..." oninput="renderGaragesBaseTable()">
            </div>

            <div style="overflow-x: auto;">
                <table>
                    <thead>
                        <tr>
                            <th style="width:70px;">Очередь</th>
                            <th>Гаражный №</th>
                            <th>Модель / Примечание</th>
                            <th style="text-align:right;">Действия</th>
                        </tr>
                    </thead>
                    <tbody id="garagesBaseTableBody"></tbody>
                </table>
            </div>
        </div>

        <!-- ВКЛАДКА 4: Журнал всех рейсов с фильтрацией и историей изменений -->
        <div id="adminHistoryTab" class="card hidden">
            <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:10px; margin-bottom:15px;">
                <h2 style="margin:0;">Журнал всех выполненных рейсов</h2>
                <button class="secondary" onclick="resetAdminFilters()">Сбросить фильтры</button>
            </div>

            <div class="filter-grid">
                <div class="form-group" style="margin-bottom:0;">
                    <label>Табель № или ФИО</label>
                    <input type="text" id="adminFilterTabel" placeholder="Например: 1045" oninput="renderAdminTable()">
                </div>
                <div class="form-group" style="margin-bottom:0;">
                    <label>Гаражный № (только цифры)</label>
                    <input type="text" inputmode="numeric" pattern="[0-9]*" id="adminFilterGarage" placeholder="Например: 052" oninput="enforceDigitsOnly(this); renderAdminTable();">
                </div>
                <div class="form-group" style="margin-bottom:0;">
                    <label>Дата</label>
                    <input type="date" id="adminFilterDate" onchange="renderAdminTable()">
                </div>
                <div class="form-group" style="margin-bottom:0;">
                    <label>Смена</label>
                    <select id="adminFilterShift" onchange="renderAdminTable()">
                        <option value="all">Все смены</option>
                        <option value="День">☀️ День</option>
                        <option value="Ночь">🌙 Ночь</option>
                    </select>
                </div>
            </div>

            <div class="stats-bar" style="margin-top: 12px;">
                <span>Найдено записей: <strong id="adminFilteredCount">0</strong></span>
                <span>Сумма рейсов: <strong id="adminFilteredTripsSum">0</strong></span>
            </div>

            <div style="overflow-x: auto;">
                <table>
                    <thead>
                        <tr>
                            <th>Дата / Смена</th>
                            <th>Гараж / Водитель</th>
                            <th>Рейсы и история</th>
                            <th style="text-align:right;">Действия</th>
                        </tr>
                    </thead>
                    <tbody id="adminTripsTableBody"></tbody>
                </table>
            </div>
        </div>

        <!-- ВКЛАДКА 5: Вопросы водителей и ответы диспетчера -->
        <div id="adminQuestionsTab" class="card hidden">
            <h2>Вопросы от водителей</h2>
            <div class="row" style="margin-bottom: 15px;">
                <div class="form-group" style="margin-bottom:0;">
                    <label>Поиск по табелю или тексту</label>
                    <input type="text" id="adminFilterQuestionsText" placeholder="Введите табель или слово..." oninput="renderAdminQuestions()">
                </div>
                <div class="form-group" style="margin-bottom:0;">
                    <label>Статус</label>
                    <select id="adminFilterQuestionsStatus" onchange="renderAdminQuestions()">
                        <option value="all">Все вопросы</option>
                        <option value="pending">Ожидают ответа</option>
                        <option value="answered">С ответом</option>
                    </select>
                </div>
            </div>

            <div id="adminQuestionsList"></div>
        </div>
    </div>

</div>

<!-- ==================== МОДАЛЬНОЕ ОКНО ВХОДА / РЕГИСТРАЦИИ ==================== -->
<div id="authModal" class="modal-overlay hidden">
    <div class="modal">
        <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:15px;">
            <h2 id="authModalTitle" style="margin:0;">Вход диспетчера</h2>
            <button class="secondary" onclick="closeAuthModal()" style="padding:4px 10px;">✕</button>
        </div>
        <p id="authModalDesc" style="font-size: 0.85rem; color: var(--text-muted); margin-bottom: 15px;"></p>

        <form onsubmit="handleAuth(event)">
            <div class="form-group">
                <label>Ваш логин</label>
                <input type="text" id="authLogin" required placeholder="Придумайте или введите логин">
            </div>
            <div class="form-group">
                <label>Пароль</label>
                <input type="password" id="authPassword" required placeholder="••••••••">
            </div>
            <button type="submit" id="authSubmitBtn">Войти</button>
        </form>
    </div>
</div>

<!-- ==================== МОДАЛЬНОЕ ОКНО ПЕРЕРЕГИСТРАЦИИ САМОСВАЛА ==================== -->
<div id="reRegisterGarageModal" class="modal-overlay hidden">
    <div class="modal">
        <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:15px;">
            <h2 style="margin:0;">Перерегистрация самосвала</h2>
            <button class="secondary" onclick="closeReRegisterGarageModal()" style="padding:4px 10px;">✕</button>
        </div>
        <p style="font-size: 0.84rem; color: var(--text-muted); margin-bottom: 14px;">
            Измените гаражный номер, модель/примечание или позицию в очереди самосвалов.
        </p>

        <form onsubmit="saveReRegisteredGarage(event)">
            <input type="hidden" id="reRegOldGarage">

            <div class="form-group">
                <label>Новый гаражный номер (только цифры) *</label>
                <input type="text" inputmode="numeric" pattern="[0-9]*" id="reRegNewGarage" required oninput="enforceDigitsOnly(this)">
            </div>

            <div class="form-group">
                <label>Модель / Примечание</label>
                <input type="text" id="reRegNote" placeholder="Например: КАМАЗ-6520">
            </div>

            <div class="form-group">
                <label>Позиция в очерёдности списка</label>
                <input type="number" id="reRegPosition" min="1" required>
            </div>

            <div class="form-group" style="margin-bottom:18px;">
                <label style="display:flex; align-items:center; gap:8px; cursor:pointer; color:var(--text);">
                    <input type="checkbox" id="reRegUpdateJournal" checked style="width:auto;">
                    Обновить этот гаражный номер в прошлых записях журнала рейсов
                </label>
            </div>

            <button type="submit">Сохранить перерегистрацию</button>
        </form>
    </div>
</div>

<!-- ==================== МОДАЛЬНОЕ ОКНО РЕДАКТИРОВАНИЯ ЗАПИСИ ==================== -->
<div id="editTripModal" class="modal-overlay hidden">
    <div class="modal">
        <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:15px;">
            <h2 style="margin:0;">Изменение записи о рейсах</h2>
            <button class="secondary" onclick="closeEditModal()" style="padding:4px 10px;">✕</button>
        </div>

        <form onsubmit="saveEditedTrip(event)">
            <input type="hidden" id="editTripId">

            <div class="row">
                <div class="form-group">
                    <label>Табельный номер (только цифры) *</label>
                    <input type="text" inputmode="numeric" pattern="[0-9]*" id="editTripTabel" required oninput="enforceDigitsOnly(this)">
                </div>
                <div class="form-group">
                    <label>Гаражный номер (только цифры) *</label>
                    <input type="text" inputmode="numeric" pattern="[0-9]*" id="editTripGarage" required oninput="enforceDigitsOnly(this)">
                </div>
            </div>

            <div class="row">
                <div class="form-group">
                    <label>Дата *</label>
                    <input type="date" id="editTripDate" required>
                </div>
                <div class="form-group">
                    <label>Смена *</label>
                    <select id="editTripShift" required>
                        <option value="День">☀️ День</option>
                        <option value="Ночь">🌙 Ночь</option>
                    </select>
                </div>
            </div>

            <div class="form-group">
                <label>Количество рейсов *</label>
                <input type="number" id="editTripTrips" min="1" max="100" required>
            </div>

            <button type="submit">Сохранить изменения</button>
        </form>
    </div>
</div>

<!-- ==================== МОДАЛЬНОЕ ОКНО ИСТОРИИ ЗАПИСИ ==================== -->
<div id="historyModal" class="modal-overlay hidden">
    <div class="modal">
        <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:15px;">
            <h2 style="margin:0;">История создания и изменений</h2>
            <button class="secondary" onclick="closeHistoryModal()" style="padding:4px 10px;">✕</button>
        </div>
        <div id="historyModalContent"></div>
    </div>
</div>

<script>
    // =========================================================================
    // ХРАНИЛИЩЕ ДАННЫХ И СОСТОЯНИЯ В БРАУЗЕРЕ
    // =========================================================================
    const SESSION_KEY = 'dump_admin_session';
    const SESSION_PREFIX = 'DUMP_SESSION:';

    function safeJsonParse(key, fallback) {
        try {
            const raw = localStorage.getItem(key);
            return raw ? JSON.parse(raw) : fallback;
        } catch (err) {
            return fallback;
        }
    }

    function safeSessionStorageParse(key, fallback) {
        try {
            const raw = sessionStorage.getItem(key);
            return raw ? JSON.parse(raw) : fallback;
        } catch (err) {
            return fallback;
        }
    }

    let driversMap = safeJsonParse('dump_drivers_map', {});
    let garagesMap = safeJsonParse('dump_garages_map', {});
    let garagesOrder = safeJsonParse('dump_garages_order', []);
    let tripsLog = safeJsonParse('dump_trips_log', []);
    let questionsLog = safeJsonParse('dump_questions_log', []);
    let adminAccount = safeJsonParse('dump_admin_acc', null);
    let queueDrafts = safeJsonParse('dump_queue_drafts', {});

    // Индекс активной строчки в списке самосвалов при заполнении
    let activeQueueRowIndex = null;

    // Состояние inline-подтверждения для удаления или изменения
    let pendingActionConfirm = null;

    function clearPendingActionConfirm() {
        pendingActionConfirm = null;
    }

    function toggleActionConfirm(type, targetKey, messageText, onConfirmCallback, containerId) {
        if (
            pendingActionConfirm &&
            pendingActionConfirm.type === type &&
            String(pendingActionConfirm.targetKey) === String(targetKey)
        ) {
            pendingActionConfirm = null;
            renderCurrentConfirmContainer(containerId);
            return;
        }

        pendingActionConfirm = {
            type,
            targetKey: String(targetKey),
            messageText,
            onConfirm: onConfirmCallback,
            containerId
        };
        renderCurrentConfirmContainer(containerId);
    }

    function executePendingActionConfirm() {
        if (!pendingActionConfirm) return;
        const cb = pendingActionConfirm.onConfirm;
        pendingActionConfirm = null;
        if (typeof cb === 'function') {
            cb();
        }
    }

    function renderCurrentConfirmContainer(containerId) {
        if (!containerId) return;
        const box = document.getElementById(containerId);
        if (!box) return;

        if (!pendingActionConfirm || pendingActionConfirm.containerId !== containerId) {
            box.classList.add('hidden');
            box.innerHTML = '';
            return;
        }

        const isDelete = pendingActionConfirm.type === 'delete';
        const yesBtnClass = isDelete ? 'confirm-yes-delete' : 'confirm-yes-edit';
        const yesBtnLabel = isDelete ? 'Да, удалить' : 'Да, изменить';
        const boxModeClass = isDelete ? 'confirm-delete' : 'confirm-edit';

        box.className = `inline-confirm-box ${boxModeClass}`;
        box.innerHTML = `
            <span class="inline-confirm-text">${escapeHtml(pendingActionConfirm.messageText)}</span>
            <span class="inline-confirm-actions">
                <button type="button" class="${yesBtnClass}" onclick="executePendingActionConfirm()">${yesBtnLabel}</button>
                <button type="button" class="confirm-cancel-btn" onclick="clearPendingActionConfirm(); renderCurrentConfirmContainer('${escapeHtml(containerId)}')">Отмена</button>
            </span>
        `;
        box.classList.remove('hidden');
    }

    function saveSessionState(loggedIn, operator) {
        if (loggedIn && operator) {
            const payload = JSON.stringify({
                loggedIn: true,
                operator: String(operator)
            });
            try { localStorage.setItem(SESSION_KEY, payload); } catch (e) {}
            try { sessionStorage.setItem(SESSION_KEY, payload); } catch (e) {}
            try { window.name = SESSION_PREFIX + payload; } catch (e) {}
        } else {
            try { localStorage.removeItem(SESSION_KEY); } catch (e) {}
            try { sessionStorage.removeItem(SESSION_KEY); } catch (e) {}
            try {
                if (typeof window.name === 'string' && window.name.startsWith(SESSION_PREFIX)) {
                    window.name = '';
                }
            } catch (e) {}
        }
    }

    function restoreSessionState() {
        const fromLocal = safeJsonParse(SESSION_KEY, null);
        if (fromLocal && fromLocal.loggedIn && fromLocal.operator) {
            return String(fromLocal.operator);
        }

        const fromSession = safeSessionStorageParse(SESSION_KEY, null);
        if (fromSession && fromSession.loggedIn && fromSession.operator) {
            return String(fromSession.operator);
        }

        try {
            if (typeof window.name === 'string' && window.name.startsWith(SESSION_PREFIX)) {
                const parsed = JSON.parse(window.name.slice(SESSION_PREFIX.length));
                if (parsed && parsed.loggedIn && parsed.operator) {
                    return String(parsed.operator);
                }
            }
        } catch (e) {}

        return null;
    }

    const restoredOperator = restoreSessionState();
    let isAdminLoggedIn = Boolean(restoredOperator);
    let currentOperator = restoredOperator;
    let currentAdminTab = localStorage.getItem('dump_admin_tab') || 'add';
    let currentEntryMode = localStorage.getItem('dump_entry_mode') || 'queue';
    let currentSearch = { tabel: '', garage: '' };

    function saveQueueDrafts() {
        try {
            localStorage.setItem('dump_queue_drafts', JSON.stringify(queueDrafts));
        } catch (err) {
            console.error('Не удалось сохранить черновики очереди:', err);
        }
    }

    function saveData() {
        normalizeGaragesOrder();
        try { localStorage.setItem('dump_drivers_map', JSON.stringify(driversMap)); } catch (e) {}
        try { localStorage.setItem('dump_garages_map', JSON.stringify(garagesMap)); } catch (e) {}
        try { localStorage.setItem('dump_garages_order', JSON.stringify(garagesOrder)); } catch (e) {}
        try { localStorage.setItem('dump_trips_log', JSON.stringify(tripsLog)); } catch (e) {}
        try { localStorage.setItem('dump_questions_log', JSON.stringify(questionsLog)); } catch (e) {}
        saveQueueDrafts();
        updateUnansweredBadge();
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
                if (!seen.has(g)) {
                    cleaned.push(g);
                    seen.add(g);
                }
            });

        garagesOrder = cleaned;
        try { localStorage.setItem('dump_garages_order', JSON.stringify(garagesOrder)); } catch (e) {}
    }

    function setInitialDates() {
        const now = new Date();
        const yyyy = now.getFullYear();
        const mm = String(now.getMonth() + 1).padStart(2, '0');
        const dd = String(now.getDate()).padStart(2, '0');
        const todayStr = `${yyyy}-${mm}-${dd}`;

        const savedDate = localStorage.getItem('dump_shared_date') || todayStr;
        const savedShift = localStorage.getItem('dump_shared_shift') || 'День';

        document.getElementById('adminDate').value = savedDate;
        document.getElementById('queueDate').value = savedDate;
        document.getElementById('adminShift').value = savedShift;
        document.getElementById('queueShift').value = savedShift;
    }

    function syncSharedDate(sourceId) {
        const val = document.getElementById(sourceId).value;
        if (!val) return;
        try { localStorage.setItem('dump_shared_date', val); } catch (e) {}
        document.getElementById('adminDate').value = val;
        document.getElementById('queueDate').value = val;
        updateSingleActiveBanner();
    }

    function syncSharedShift(sourceId) {
        const val = document.getElementById(sourceId).value;
        if (!val) return;
        try { localStorage.setItem('dump_shared_shift', val); } catch (e) {}
        document.getElementById('adminShift').value = val;
        document.getElementById('queueShift').value = val;
        updateSingleActiveBanner();
    }

    function enforceDigitsOnly(inputEl) {
        if (!inputEl) return;
        const cleaned = inputEl.value.replace(/\D+/g, '');
        if (inputEl.value !== cleaned) {
            inputEl.value = cleaned;
        }
    }

    function getNowFormatted() {
        const d = new Date();
        const pad = n => String(n).padStart(2, '0');
        return `${pad(d.getDate())}.${pad(d.getMonth() + 1)}.${d.getFullYear()} в ${pad(d.getHours())}:${pad(d.getMinutes())}`;
    }

    function escapeHtml(str) {
        if (!str) return '';
        return String(str)
            .replace(/&/g, '&amp;')
            .replace(/</g, '&lt;')
            .replace(/>/g, '&gt;')
            .replace(/"/g, '&quot;');
    }

    // =========================================================================
    // ПЕРЕХОД НА ГЛАВНУЮ СТРАНИЦУ И АВТОРИЗАЦИЯ ДИСПЕТЧЕРА
    // =========================================================================
    function goToHomePage() {
        clearPendingActionConfirm();
        closeAuthModal();
        closeEditModal();
        closeHistoryModal();
        closeReRegisterGarageModal();

        document.getElementById('adminView').classList.add('hidden');
        document.getElementById('driverView').classList.remove('hidden');
        document.getElementById('homeHeaderBtn').classList.add('hidden');

        if (isAdminLoggedIn && currentOperator) {
            const badge = document.getElementById('activeOperatorBadge');
            badge.textContent = `👤 ${currentOperator}`;
            badge.classList.remove('hidden');
            document.getElementById('authHeaderBtn').textContent = 'Кабинет диспетчера';
        } else {
            document.getElementById('activeOperatorBadge').classList.add('hidden');
            document.getElementById('authHeaderBtn').textContent = 'Вход диспетчера';
        }
    }

    function openAuthModal() {
        if (isAdminLoggedIn && currentOperator) {
            const adminViewHidden = document.getElementById('adminView').classList.contains('hidden');
            if (adminViewHidden) {
                enterAdminMode(currentOperator);
                return;
            }
            isAdminLoggedIn = false;
            currentOperator = null;
            saveSessionState(false, null);
            document.getElementById('activeOperatorBadge').classList.add('hidden');
            goToHomePage();
            return;
        }

        const modal = document.getElementById('authModal');
        const title = document.getElementById('authModalTitle');
        const desc = document.getElementById('authModalDesc');
        const btn = document.getElementById('authSubmitBtn');

        if (!adminAccount) {
            title.textContent = 'Регистрация владельца';
            desc.textContent = 'Создайте единственную учётную запись для себя. После регистрации создание других аккаунтов будет заблокировано.';
            btn.textContent = 'Зарегистрировать и войти';
        } else {
            title.textContent = 'Вход для диспетчера';
            desc.textContent = 'Введите ваш логин и пароль для управления рейсами и базой.';
            btn.textContent = 'Войти в кабинет';
        }
        modal.classList.remove('hidden');
    }

    function closeAuthModal() {
        document.getElementById('authModal').classList.add('hidden');
    }

    function handleAuth(e) {
        e.preventDefault();
        const login = document.getElementById('authLogin').value.trim();
        const pass = document.getElementById('authPassword').value.trim();

        if (!adminAccount) {
            adminAccount = { login, pass };
            try { localStorage.setItem('dump_admin_acc', JSON.stringify(adminAccount)); } catch (err) {}
            enterAdminMode(login);
        } else {
            if (login === adminAccount.login && pass === adminAccount.pass) {
                enterAdminMode(login);
            } else {
                alert('Неверный логин или пароль!');
            }
        }
    }

    function enterAdminMode(login) {
        isAdminLoggedIn = true;
        currentOperator = String(login);
        saveSessionState(true, currentOperator);
        closeAuthModal();

        const badge = document.getElementById('activeOperatorBadge');
        badge.textContent = `👤 ${currentOperator}`;
        badge.classList.remove('hidden');
        document.getElementById('driverView').classList.add('hidden');
        document.getElementById('adminView').classList.remove('hidden');
        document.getElementById('homeHeaderBtn').classList.remove('hidden');
        document.getElementById('authHeaderBtn').textContent = 'Выйти';

        applyEntryModeUI(currentEntryMode);
        applyAdminTabUI(currentAdminTab);
    }

    // =========================================================================
    // УПРАВЛЕНИЕ ВКЛАДКАМИ И РЕЖИМАМИ ВНЕСЕНИЯ
    // =========================================================================
    function applyEntryModeUI(mode) {
        clearPendingActionConfirm();
        currentEntryMode = (mode === 'single') ? 'single' : 'queue';
        try { localStorage.setItem('dump_entry_mode', currentEntryMode); } catch (e) {}

        const queueModeEl = document.getElementById('entryQueueMode');
        const singleModeEl = document.getElementById('entrySingleMode');
        const queueBtn = document.getElementById('modeQueueBtn');
        const singleBtn = document.getElementById('modeSingleBtn');

        if (currentEntryMode === 'queue') {
            queueModeEl.classList.remove('hidden');
            singleModeEl.classList.add('hidden');
            queueBtn.classList.add('active');
            singleBtn.classList.remove('active');
            renderQueueEntryTable();
        } else {
            queueModeEl.classList.add('hidden');
            singleModeEl.classList.remove('hidden');
            queueBtn.classList.remove('active');
            singleBtn.classList.add('active');
            updateSingleActiveBanner();
        }
    }

    function switchEntryMode(mode) {
        hideFormMessages();
        applyEntryModeUI(mode);
    }

    function applyAdminTabUI(tab) {
        clearPendingActionConfirm();
        const validTabs = ['add', 'drivers', 'garages', 'history', 'questions'];
        currentAdminTab = validTabs.includes(tab) ? tab : 'add';
        try { localStorage.setItem('dump_admin_tab', currentAdminTab); } catch (e) {}

        document.getElementById('adminAddTab').classList.add('hidden');
        document.getElementById('adminDriversTab').classList.add('hidden');
        document.getElementById('adminGaragesTab').classList.add('hidden');
        document.getElementById('adminHistoryTab').classList.add('hidden');
        document.getElementById('adminQuestionsTab').classList.add('hidden');

        document.getElementById('tabAddBtn').classList.remove('active');
        document.getElementById('tabDriversBtn').classList.remove('active');
        document.getElementById('tabGaragesBtn').classList.remove('active');
        document.getElementById('tabHistoryBtn').classList.remove('active');
        document.getElementById('tabQuestionsBtn').classList.remove('active');

        if (currentAdminTab === 'add') {
            document.getElementById('adminAddTab').classList.remove('hidden');
            document.getElementById('tabAddBtn').classList.add('active');
            renderQueueEntryTable();
            updateSingleActiveBanner();
        } else if (currentAdminTab === 'drivers') {
            document.getElementById('adminDriversTab').classList.remove('hidden');
            document.getElementById('tabDriversBtn').classList.add('active');
            renderDriversBaseTable();
        } else if (currentAdminTab === 'garages') {
            document.getElementById('adminGaragesTab').classList.remove('hidden');
            document.getElementById('tabGaragesBtn').classList.add('active');
            renderGaragesBaseTable();
        } else if (currentAdminTab === 'history') {
            document.getElementById('adminHistoryTab').classList.remove('hidden');
            document.getElementById('tabHistoryBtn').classList.add('active');
            renderAdminTable();
        } else {
            document.getElementById('adminQuestionsTab').classList.remove('hidden');
            document.getElementById('tabQuestionsBtn').classList.add('active');
            renderAdminQuestions();
        }
    }

    function switchAdminTab(tab) {
        applyAdminTabUI(tab);
    }

    // =========================================================================
    // БАЗА ВОДИТЕЛЕЙ (Регистрация, редактирование, удаление с inline-подтверждением)
    // =========================================================================
    function registerDriverInBase(e) {
        e.preventDefault();
        const tabelInput = document.getElementById('baseDriverTabel');
        enforceDigitsOnly(tabelInput);
        const tabel = tabelInput.value.trim();
        const name = document.getElementById('baseDriverName').value.trim();

        if (!tabel) {
            alert('Табельный номер должен содержать только цифры.');
            return;
        }

        driversMap[tabel] = name;
        saveData();

        tabelInput.value = '';
        document.getElementById('baseDriverName').value = '';
        clearPendingActionConfirm();
        renderDriversBaseTable();
        autoFillDriverName();
        renderQueueEntryTable();
    }

    function promptEditDriverInBase(tabel, containerId) {
        toggleActionConfirm(
            'edit',
            `driver_${tabel}`,
            `Изменить ФИО водителя №${tabel} (${driversMap[tabel]})?`,
            () => {
                const currentName = driversMap[tabel];
                const newName = prompt(`Введите новое ФИО для табеля №${tabel}:`, currentName);
                if (newName && newName.trim() !== '') {
                    driversMap[tabel] = newName.trim();
                    saveData();
                    renderDriversBaseTable();
                    renderAdminTable();
                    renderAdminQuestions();
                    autoFillDriverName();
                    renderQueueEntryTable();
                }
            },
            containerId
        );
    }

    function promptDeleteDriverFromBase(tabel, containerId) {
        toggleActionConfirm(
            'delete',
            `driver_${tabel}`,
            `Удалить водителя ${driversMap[tabel]} (№${tabel})?`,
            () => {
                delete driversMap[tabel];
                saveData();
                renderDriversBaseTable();
                autoFillDriverName();
                renderQueueEntryTable();
            },
            containerId
        );
    }

    function renderDriversBaseTable() {
        const tbody = document.getElementById('driversBaseTableBody');
        const query = document.getElementById('searchBaseInput').value.toLowerCase().trim();
        const entries = Object.entries(driversMap);

        document.getElementById('driversTotalCount').textContent = entries.length;
        tbody.innerHTML = '';

        const filtered = entries.filter(([tabel, name]) => {
            return tabel.toLowerCase().includes(query) || name.toLowerCase().includes(query);
        });

        if (filtered.length === 0) {
            tbody.innerHTML = '<tr><td colspan="3" style="text-align:center; color:var(--text-muted);">Водители не найдены</td></tr>';
            return;
        }

        filtered.sort((a, b) => a[0].localeCompare(b[0], undefined, { numeric: true }));

        filtered.forEach(([tabel, name]) => {
            const boxId = `driverConfirm_${tabel}`;
            const tr = document.createElement('tr');
            tr.innerHTML = `
                <td><strong>№${escapeHtml(tabel)}</strong></td>
                <td>${escapeHtml(name)}</td>
                <td style="text-align:right;">
                    <div style="white-space:nowrap;">
                        <button class="edit-btn" onclick="promptEditDriverInBase('${escapeHtml(tabel)}', '${boxId}')">Изменить</button>
                        <button class="danger" onclick="promptDeleteDriverFromBase('${escapeHtml(tabel)}', '${boxId}')">Удалить</button>
                    </div>
                    <div id="${boxId}" class="hidden"></div>
                </td>
            `;
            tbody.appendChild(tr);
            if (pendingActionConfirm && pendingActionConfirm.containerId === boxId) {
                renderCurrentConfirmContainer(boxId);
            }
        });
    }

    // =========================================================================
    // БАЗА САМОСВАЛОВ (Регистрация, очерёдность, перерегистрация, удаление)
    // =========================================================================
    function registerGarageInBase(e) {
        e.preventDefault();
        const garageInput = document.getElementById('baseGarageNumber');
        enforceDigitsOnly(garageInput);
        const garage = garageInput.value.trim();
        const note = document.getElementById('baseGarageNote').value.trim();

        if (!garage) {
            alert('Гаражный номер должен содержать только цифры.');
            return;
        }

        garagesMap[garage] = note;
        if (!garagesOrder.includes(garage)) {
            garagesOrder.push(garage);
        }
        saveData();

        garageInput.value = '';
        document.getElementById('baseGarageNote').value = '';
        clearPendingActionConfirm();
        renderGaragesBaseTable();
        renderQueueEntryTable();
        autoFillGarageInfo();
    }

    function moveGarageInOrder(garage, direction) {
        clearPendingActionConfirm();
        normalizeGaragesOrder();
        const idx = garagesOrder.indexOf(garage);
        if (idx === -1) return;
        const targetIdx = idx + direction;
        if (targetIdx < 0 || targetIdx >= garagesOrder.length) return;

        const temp = garagesOrder[idx];
        garagesOrder[idx] = garagesOrder[targetIdx];
        garagesOrder[targetIdx] = temp;

        saveData();
        renderGaragesBaseTable();
        renderQueueEntryTable();
    }

    function promptReRegisterGarageModal(garage, containerId) {
        toggleActionConfirm(
            'edit',
            `garage_${garage}`,
            `Изменить / перерегистрировать Гар. №${garage}?`,
            () => {
                normalizeGaragesOrder();
                const pos = garagesOrder.indexOf(garage);
                document.getElementById('reRegOldGarage').value = garage;
                document.getElementById('reRegNewGarage').value = garage;
                document.getElementById('reRegNote').value = garagesMap[garage] || '';
                document.getElementById('reRegPosition').value = pos >= 0 ? pos + 1 : 1;
                document.getElementById('reRegUpdateJournal').checked = true;
                document.getElementById('reRegisterGarageModal').classList.remove('hidden');
            },
            containerId
        );
    }

    function closeReRegisterGarageModal() {
        document.getElementById('reRegisterGarageModal').classList.add('hidden');
    }

    function saveReRegisteredGarage(e) {
        e.preventDefault();
        const oldGarage = document.getElementById('reRegOldGarage').value.trim();
        const newGarageInput = document.getElementById('reRegNewGarage');
        enforceDigitsOnly(newGarageInput);
        const newGarage = newGarageInput.value.trim();
        const newNote = document.getElementById('reRegNote').value.trim();
        let newPos = parseInt(document.getElementById('reRegPosition').value, 10) - 1;
        const updateJournal = document.getElementById('reRegUpdateJournal').checked;

        if (!newGarage) {
            alert('Гаражный номер должен содержать только цифры.');
            return;
        }

        normalizeGaragesOrder();
        const withoutOld = garagesOrder.filter(g => g !== oldGarage && g !== newGarage);
        if (isNaN(newPos) || newPos < 0) newPos = 0;
        if (newPos > withoutOld.length) newPos = withoutOld.length;
        withoutOld.splice(newPos, 0, newGarage);

        delete garagesMap[oldGarage];
        garagesMap[newGarage] = newNote;
        garagesOrder = withoutOld;

        if (queueDrafts[oldGarage]) {
            queueDrafts[newGarage] = queueDrafts[oldGarage];
            delete queueDrafts[oldGarage];
        }

        if (updateJournal && newGarage !== oldGarage) {
            const nowText = getNowFormatted();
            const editor = currentOperator || 'Диспетчер';
            tripsLog.forEach(item => {
                if ((item.garage || '') === oldGarage) {
                    item.garage = newGarage;
                    item.isEdited = true;
                    item.updatedBy = editor;
                    item.updatedAt = nowText;
                    if (!Array.isArray(item.history)) item.history = [];
                    item.history.unshift({
                        action: 'Перерегистрация самосвала',
                        user: editor,
                        at: nowText,
                        summary: `гар. №: ${oldGarage} → ${newGarage}`
                    });
                }
            });
        }

        saveData();
        closeReRegisterGarageModal();
        renderGaragesBaseTable();
        renderQueueEntryTable();
        renderAdminTable();
        autoFillGarageInfo();
    }

    function promptDeleteGarageFromBase(garage, containerId) {
        toggleActionConfirm(
            'delete',
            `garage_${garage}`,
            `Удалить самосвал Гар. №${garage}?`,
            () => {
                delete garagesMap[garage];
                garagesOrder = garagesOrder.filter(g => g !== garage);
                delete queueDrafts[garage];
                saveData();
                renderGaragesBaseTable();
                renderQueueEntryTable();
                autoFillGarageInfo();
            },
            containerId
        );
    }

    function renderGaragesBaseTable() {
        const tbody = document.getElementById('garagesBaseTableBody');
        if (!tbody) return;

        normalizeGaragesOrder();
        const query = document.getElementById('searchGarageBaseInput').value.toLowerCase().trim();
        document.getElementById('garagesTotalCount').textContent = garagesOrder.length;
        tbody.innerHTML = '';

        const rowsWithOrder = garagesOrder.map((garage, index) => ({
            garage,
            orderNum: index + 1,
            note: garagesMap[garage] || ''
        }));

        const filtered = rowsWithOrder.filter(({ garage, note }) => {
            return garage.toLowerCase().includes(query) || note.toLowerCase().includes(query);
        });

        if (filtered.length === 0) {
            tbody.innerHTML = '<tr><td colspan="4" style="text-align:center; color:var(--text-muted);">Самосвалы не найдены</td></tr>';
            return;
        }

        filtered.forEach(({ garage, orderNum, note }) => {
            const boxId = `garageConfirm_${garage}`;
            const tr = document.createElement('tr');
            tr.innerHTML = `
                <td><span class="queue-pos-badge">${orderNum}</span></td>
                <td><span class="garage-tag garage-tag-lg">Гар. №${escapeHtml(garage)}</span></td>
                <td>${escapeHtml(note || '—')}</td>
                <td style="text-align:right;">
                    <div style="white-space:nowrap;">
                        <button class="order-btn" title="Выше в очереди" onclick="moveGarageInOrder('${escapeHtml(garage)}', -1)">↑</button>
                        <button class="order-btn" title="Ниже в очереди" onclick="moveGarageInOrder('${escapeHtml(garage)}', 1)">↓</button>
                        <button class="edit-btn" onclick="promptReRegisterGarageModal('${escapeHtml(garage)}', '${boxId}')">Перерегистрировать</button>
                        <button class="danger" onclick="promptDeleteGarageFromBase('${escapeHtml(garage)}', '${boxId}')">Удалить</button>
                    </div>
                    <div id="${boxId}" class="hidden"></div>
                </td>
            `;
            tbody.appendChild(tr);
            if (pendingActionConfirm && pendingActionConfirm.containerId === boxId) {
                renderCurrentConfirmContainer(boxId);
            }
        });
    }

    // =========================================================================
    // РЕЖИМ СПИСКА САМОСВАЛОВ ПО ОЧЕРЁДНОСТИ + ПОДСВЕТКА АКТИВНОЙ СТРОЧКИ
    // =========================================================================
    function setActiveQueueRow(rowIndex) {
        activeQueueRowIndex = rowIndex;
        const rows = document.querySelectorAll('#queueEntryTableBody tr[data-row-index]');
        rows.forEach(tr => {
            const idx = Number(tr.dataset.rowIndex);
            if (rowIndex !== null && idx === rowIndex) {
                tr.classList.add('queue-row-active');
            } else {
                tr.classList.remove('queue-row-active');
            }
        });
    }

    function handleQueueRowFocusOut(e, rowIndex) {
        const nextTarget = e.relatedTarget;
        const currentRow = document.querySelector(`#queueEntryTableBody tr[data-row-index="${rowIndex}"]`);
        if (currentRow && nextTarget && currentRow.contains(nextTarget)) {
            return;
        }
        setTimeout(() => {
            const activeEl = document.activeElement;
            const activeTr = activeEl ? activeEl.closest('#queueEntryTableBody tr[data-row-index]') : null;
            if (!activeTr) {
                setActiveQueueRow(null);
            }
        }, 0);
    }

    function renderQueueEntryTable() {
        const tbody = document.getElementById('queueEntryTableBody');
        if (!tbody) return;

        normalizeGaragesOrder();
        document.getElementById('queueGaragesCount').textContent = garagesOrder.length;
        tbody.innerHTML = '';

        if (garagesOrder.length === 0) {
            tbody.innerHTML = `
                <tr>
                    <td colspan="5" style="text-align:center; color:var(--text-muted); padding: 20px;">
                        Список самосвалов пуст. Добавьте самосвалы во вкладке «База самосвалов».
                    </td>
                </tr>
            `;
            updateQueueSummaryStats();
            return;
        }

        garagesOrder.forEach((garage, idx) => {
            if (!queueDrafts[garage]) {
                queueDrafts[garage] = { tabel: '', trips: '' };
            }
            const draft = queueDrafts[garage];
            const isValidTabel = draft.tabel && Object.prototype.hasOwnProperty.call(driversMap, draft.tabel);
            const isInvalidTabel = draft.tabel && !isValidTabel;
            const driverName = isValidTabel ? driversMap[draft.tabel] : '';
            const isRowActive = activeQueueRowIndex === idx;

            const tr = document.createElement('tr');
            tr.dataset.rowIndex = String(idx);
            if (isRowActive) {
                tr.classList.add('queue-row-active');
            }

            tr.innerHTML = `
                <td><span class="queue-pos-badge">${idx + 1}</span></td>
                <td>
                    <span class="garage-tag garage-tag-lg">Гар. №${escapeHtml(garage)}</span>
                    <div style="font-size:0.8rem; color:var(--text-muted); margin-top:4px;">${escapeHtml(garagesMap[garage] || 'Без примечания')}</div>
                </td>
                <td>
                    <input type="text" inputmode="numeric" pattern="[0-9]*"
                           class="compact-input queue-tabel-input ${isInvalidTabel ? 'input-invalid' : ''}"
                           data-garage="${escapeHtml(garage)}"
                           data-row-index="${idx}"
                           value="${escapeHtml(draft.tabel)}"
                           placeholder="Табель"
                           onfocus="setActiveQueueRow(${idx})"
                           onfocusout="handleQueueRowFocusOut(event, ${idx})"
                           oninput="onQueueTabelInput(this, ${idx})"
                           onkeydown="onQueueTabelKeydown(event, ${idx})"
                           onblur="onQueueTabelBlur(this, ${idx})">
                    <div id="queueTabelHint_${idx}" class="hint-error ${isInvalidTabel ? '' : 'hidden'}">
                        ${isInvalidTabel ? `✕ Нет в базе водителей` : ''}
                    </div>
                </td>
                <td>
                    <input type="text" readonly tabindex="-1"
                           class="compact-input"
                           id="queueDriverName_${idx}"
                           value="${escapeHtml(driverName)}"
                           placeholder="Авто по табелю">
                </td>
                <td>
                    <input type="number" min="1" max="100"
                           class="compact-input queue-trips-input"
                           data-garage="${escapeHtml(garage)}"
                           data-row-index="${idx}"
                           value="${escapeHtml(draft.trips)}"
                           placeholder="Рейсов"
                           onfocus="setActiveQueueRow(${idx})"
                           onfocusout="handleQueueRowFocusOut(event, ${idx})"
                           oninput="onQueueTripsInput(this, '${escapeHtml(garage)}', ${idx})"
                           onkeydown="onQueueTripsKeydown(event, ${idx})">
                </td>
            `;
            tbody.appendChild(tr);
        });

        updateQueueSummaryStats();
    }

    function onQueueTabelInput(inputEl, rowIndex) {
        setActiveQueueRow(rowIndex);
        enforceDigitsOnly(inputEl);
        hideFormMessages();
        const garage = inputEl.dataset.garage;
        const tabel = inputEl.value.trim();

        if (!queueDrafts[garage]) queueDrafts[garage] = { tabel: '', trips: '' };
        queueDrafts[garage].tabel = tabel;
        saveQueueDrafts();

        const nameEl = document.getElementById(`queueDriverName_${rowIndex}`);
        const hintEl = document.getElementById(`queueTabelHint_${rowIndex}`);

        if (!tabel) {
            inputEl.classList.remove('input-invalid');
            if (nameEl) nameEl.value = '';
            if (hintEl) {
                hintEl.textContent = '';
                hintEl.classList.add('hidden');
            }
        } else if (Object.prototype.hasOwnProperty.call(driversMap, tabel)) {
            inputEl.classList.remove('input-invalid');
            if (nameEl) nameEl.value = driversMap[tabel];
            if (hintEl) {
                hintEl.textContent = '';
                hintEl.classList.add('hidden');
            }
        } else {
            inputEl.classList.add('input-invalid');
            if (nameEl) nameEl.value = '';
            if (hintEl) {
                hintEl.textContent = '✕ Неправильный табельный номер';
                hintEl.classList.remove('hidden');
            }
        }

        updateQueueSummaryStats();
    }

    function onQueueTabelBlur(inputEl, rowIndex) {
        enforceDigitsOnly(inputEl);
        const garage = inputEl.dataset.garage;
        const tabel = inputEl.value.trim();

        if (!tabel) return;

        if (!Object.prototype.hasOwnProperty.call(driversMap, tabel)) {
            inputEl.classList.add('input-invalid');
            const errorBox = document.getElementById('duplicateErrorAlert');
            errorBox.innerHTML = `❌ Ошибка в строке ${rowIndex + 1} (Гар. №${escapeHtml(garage)}): неправильный табельный №${escapeHtml(tabel)} — не зарегистрирован в «Базе водителей». Регистрация заблокирована.`;
            errorBox.classList.remove('hidden');
        }
    }

    function onQueueTabelKeydown(e, rowIndex) {
        if (e.key === 'Enter') {
            e.preventDefault();
            const inputEl = e.currentTarget;
            enforceDigitsOnly(inputEl);
            const garage = inputEl.dataset.garage;
            const tabel = inputEl.value.trim();

            if (tabel && !Object.prototype.hasOwnProperty.call(driversMap, tabel)) {
                inputEl.classList.add('input-invalid');
                const errorBox = document.getElementById('duplicateErrorAlert');
                errorBox.innerHTML = `❌ Ошибка в строке ${rowIndex + 1} (Гар. №${escapeHtml(garage)}): неправильный табельный №${escapeHtml(tabel)} — не зарегистрирован в «Базе водителей». Регистрация заблокирована.`;
                errorBox.classList.remove('hidden');
                return;
            }

            const tripsInputs = document.querySelectorAll('.queue-trips-input');
            if (tripsInputs[rowIndex]) {
                tripsInputs[rowIndex].focus();
            }
        }
    }

    function onQueueTripsInput(inputEl, garage, rowIndex) {
        if (typeof rowIndex === 'number') {
            setActiveQueueRow(rowIndex);
        }
        hideFormMessages();
        if (!queueDrafts[garage]) queueDrafts[garage] = { tabel: '', trips: '' };
        queueDrafts[garage].trips = inputEl.value;
        saveQueueDrafts();
        updateQueueSummaryStats();
    }

    function onQueueTripsKeydown(e, rowIndex) {
        if (e.key === 'Enter') {
            e.preventDefault();
            const tabelInputs = document.querySelectorAll('.queue-tabel-input');
            if (tabelInputs[rowIndex + 1]) {
                tabelInputs[rowIndex + 1].focus();
            }
        }
    }

    function updateQueueSummaryStats() {
        let filled = 0;
        let sum = 0;

        garagesOrder.forEach(garage => {
            const d = queueDrafts[garage];
            if (!d) return;
            const hasTabel = Boolean(d.tabel && d.tabel.trim());
            const tripsNum = parseInt(d.trips, 10);
            const hasTrips = !isNaN(tripsNum) && tripsNum > 0;
            if (hasTabel || hasTrips) {
                filled += 1;
            }
            if (hasTrips) {
                sum += tripsNum;
            }
        });

        const filledEl = document.getElementById('queueFilledCount');
        const sumEl = document.getElementById('queueTripsSum');
        if (filledEl) filledEl.textContent = filled;
        if (sumEl) sumEl.textContent = sum;
    }

    function clearQueueInputsOnly() {
        garagesOrder.forEach(garage => {
            queueDrafts[garage] = { tabel: '', trips: '' };
        });
        saveQueueDrafts();
        hideFormMessages();
        activeQueueRowIndex = null;
        renderQueueEntryTable();
        const firstTabel = document.querySelector('.queue-tabel-input');
        if (firstTabel) firstTabel.focus();
    }

    function saveQueueTrips() {
        hideFormMessages();
        const date = document.getElementById('queueDate').value;
        const shift = document.getElementById('queueShift').value;

        if (!date) {
            alert('Выберите дату смены.');
            return;
        }

        const candidateRows = [];
        const errors = [];
        let firstInvalidTabelIndex = null;

        garagesOrder.forEach((garage, idx) => {
            const draft = queueDrafts[garage] || { tabel: '', trips: '' };
            const tabel = (draft.tabel || '').replace(/\D+/g, '').trim();
            const tripsRaw = String(draft.trips || '').trim();
            const trips = parseInt(tripsRaw, 10);

            if (!tabel && !tripsRaw) {
                return;
            }

            if (!tabel) {
                errors.push(`Строка ${idx + 1} (Гар. №${garage}): не указан табельный номер.`);
                if (firstInvalidTabelIndex === null) firstInvalidTabelIndex = idx;
                return;
            }

            if (!Object.prototype.hasOwnProperty.call(driversMap, tabel)) {
                errors.push(`Строка ${idx + 1} (Гар. №${garage}): неправильный табельный №${tabel} — не зарегистрирован в «Базе водителей».`);
                if (firstInvalidTabelIndex === null) firstInvalidTabelIndex = idx;
                return;
            }

            if (!Object.prototype.hasOwnProperty.call(garagesMap, garage)) {
                errors.push(`Строка ${idx + 1}: гаражный №${garage} не зарегистрирован в «Базе самосвалов».`);
                return;
            }

            if (isNaN(trips) || trips < 1 || trips > 100) {
                errors.push(`Строка ${idx + 1} (Гар. №${garage}, Таб. №${tabel}): укажите количество рейсов от 1 до 100.`);
                return;
            }

            const duplicate = tripsLog.find(item =>
                item.tabel === tabel &&
                item.date === date &&
                (item.garage || '') === garage
            );

            if (duplicate) {
                errors.push(`Строка ${idx + 1} (Гар. №${garage}, Таб. №${tabel}): уже зарегистрирован на ${formatDateRu(date)} (${duplicate.shift}, рейсов: ${duplicate.trips}).`);
                return;
            }

            candidateRows.push({ garage, tabel, trips, fullName: driversMap[tabel] });
        });

        if (candidateRows.length === 0 && errors.length === 0) {
            alert('Заполните табельный номер и количество рейсов хотя бы для одного самосвала.');
            return;
        }

        if (errors.length > 0) {
            const errorBox = document.getElementById('duplicateErrorAlert');
            errorBox.innerHTML = `❌ Ошибка! Записи не зарегистрированы:\n• ${errors.map(escapeHtml).join('\n• ')}`;
            errorBox.classList.remove('hidden');
            if (firstInvalidTabelIndex !== null) {
                setActiveQueueRow(firstInvalidTabelIndex);
                const tabelInputs = document.querySelectorAll('.queue-tabel-input');
                if (tabelInputs[firstInvalidTabelIndex]) {
                    tabelInputs[firstInvalidTabelIndex].focus();
                }
            }
            return;
        }

        const nowText = getNowFormatted();
        const author = currentOperator || 'Диспетчер';

        candidateRows.forEach(row => {
            tripsLog.unshift({
                id: Date.now() + Math.floor(Math.random() * 10000),
                tabel: row.tabel,
                garage: row.garage,
                date,
                shift,
                trips: row.trips,
                createdBy: author,
                createdAt: nowText,
                isEdited: false,
                updatedBy: null,
                updatedAt: null,
                history: [
                    {
                        action: 'Создано (список самосвалов)',
                        user: author,
                        at: nowText,
                        summary: `Рейсов: ${row.trips}, смена: ${shift}, дата: ${formatDateRu(date)}, гар. №${row.garage}, таб. №${row.tabel}`
                    }
                ]
            });
            queueDrafts[row.garage] = { tabel: '', trips: '' };
        });

        saveData();
        activeQueueRowIndex = null;
        renderQueueEntryTable();

        const toast = document.getElementById('saveToast');
        toast.textContent = `✓ Сохранено записей: ${candidateRows.length} за ${formatDateRu(date)} (${shift}). Дата сохранена.`;
        toast.classList.remove('hidden');
    }

    // =========================================================================
    // РУЧНОЙ РЕЖИМ: ДОБАВЛЕНИЕ, ИЗМЕНЕНИЕ И ИСТОРИЯ РЕЙСОВ
    // =========================================================================
    function setSingleFormWorking(isWorking) {
        const banner = document.getElementById('singleActiveBanner');
        if (!banner) return;
        const hasValues = Boolean(
            document.getElementById('adminTabel').value.trim() ||
            document.getElementById('adminGarage').value.trim() ||
            document.getElementById('adminTrips').value.trim()
        );
        if (isWorking || hasValues) {
            banner.classList.add('is-working');
        } else {
            banner.classList.remove('is-working');
        }
        updateSingleActiveBanner();
    }

    function handleSingleFormFocusOut(e) {
        const form = e.currentTarget;
        const next = e.relatedTarget;
        if (form && next && form.contains(next)) {
            return;
        }
        setTimeout(() => {
            setSingleFormWorking(false);
        }, 0);
    }

    function updateSingleActiveBanner() {
        const banner = document.getElementById('singleActiveBanner');
        const rowEl = document.getElementById('singleActiveBannerRow');
        if (!banner || !rowEl) return;

        const tabel = document.getElementById('adminTabel').value.trim();
        const garage = document.getElementById('adminGarage').value.trim();
        const trips = document.getElementById('adminTrips').value.trim();
        const date = document.getElementById('adminDate').value;
        const shift = document.getElementById('adminShift').value;

        const driverName = tabel && driversMap[tabel] ? driversMap[tabel] : (tabel ? 'не найден в базе' : 'водитель не выбран');
        const garageDisplay = garage ? `Гар. №${escapeHtml(garage)}` : 'Гар. №—';
        const tabelDisplay = tabel ? `Таб. №${escapeHtml(tabel)} (${escapeHtml(driverName)})` : 'Таб. №—';
        const tripsDisplay = trips ? `${escapeHtml(trips)} рейс.` : '0 рейс.';
        const dateDisplay = date ? formatDateRu(date) : 'дата не выбрана';

        if (tabel || garage || trips) {
            banner.classList.add('is-working');
        }

        rowEl.innerHTML = `
            <span class="garage-tag garage-tag-lg">${garageDisplay}</span>
            <span>${tabelDisplay}</span>
            <span style="color:var(--primary); font-weight:800;">• ${tripsDisplay}</span>
            <span style="color:var(--text-muted); font-size:0.86rem;">• ${escapeHtml(dateDisplay)} (${escapeHtml(shift)})</span>
        `;
    }

    function handleFieldEnterNext(e, nextFieldId) {
        if (e.key === 'Enter') {
            e.preventDefault();
            const nextEl = document.getElementById(nextFieldId);
            if (nextEl) {
                nextEl.focus();
            }
        }
    }

    function validateTabelBeforeNext(focusOnError) {
        const tabelInput = document.getElementById('adminTabel');
        enforceDigitsOnly(tabelInput);
        const tabel = tabelInput.value.trim();
        const errorBox = document.getElementById('duplicateErrorAlert');

        if (!tabel) {
            return false;
        }

        if (!Object.prototype.hasOwnProperty.call(driversMap, tabel)) {
            errorBox.innerHTML = `❌ Ошибка: табельный №${escapeHtml(tabel)} не зарегистрирован в «Базе водителей». Сначала добавьте водителя во вкладке «База водителей».`;
            errorBox.classList.remove('hidden');
            if (focusOnError) {
                setTimeout(() => tabelInput.focus(), 0);
            }
            return false;
        }

        return true;
    }

    function handleTabelEnterNext(e) {
        if (e.key === 'Enter') {
            e.preventDefault();
            if (!validateTabelBeforeNext(true)) {
                return;
            }
            const garageEl = document.getElementById('adminGarage');
            if (garageEl) {
                garageEl.focus();
            }
        }
    }

    function validateGarageBeforeNext(focusOnError) {
        const garageInput = document.getElementById('adminGarage');
        enforceDigitsOnly(garageInput);
        const garage = garageInput.value.trim();
        const errorBox = document.getElementById('duplicateErrorAlert');

        if (!garage) {
            return false;
        }

        if (!Object.prototype.hasOwnProperty.call(garagesMap, garage)) {
            errorBox.innerHTML = `❌ Ошибка: гаражный №${escapeHtml(garage)} не зарегистрирован в «Базе самосвалов». Сначала добавьте самосвал во вкладке «База самосвалов».`;
            errorBox.classList.remove('hidden');
            if (focusOnError) {
                setTimeout(() => garageInput.focus(), 0);
            }
            return false;
        }

        return true;
    }

    function handleGarageEnterNext(e) {
        if (e.key === 'Enter') {
            e.preventDefault();
            if (!validateGarageBeforeNext(true)) {
                return;
            }
            const tripsEl = document.getElementById('adminTrips');
            if (tripsEl) {
                tripsEl.focus();
            }
        }
    }

    function handleTripsEnterNext(e) {
        if (e.key === 'Enter') {
            e.preventDefault();
            if (!validateTabelBeforeNext(true) || !validateGarageBeforeNext(true)) {
                return;
            }
            const dateEl = document.getElementById('adminDate');
            if (dateEl) {
                dateEl.focus();
            }
        }
    }

    function hideFormMessages() {
        document.getElementById('duplicateErrorAlert').classList.add('hidden');
        document.getElementById('saveToast').classList.add('hidden');
    }

    function autoFillDriverName() {
        const tabel = document.getElementById('adminTabel').value.trim();
        const nameInput = document.getElementById('adminFullName');
        const status = document.getElementById('autoFillStatus');

        if (!tabel) {
            nameInput.value = '';
            status.className = 'hint';
            status.textContent = '';
            updateSingleActiveBanner();
            return;
        }

        if (driversMap[tabel]) {
            nameInput.value = driversMap[tabel];
            status.className = 'hint';
            status.textContent = '✓ Водитель подставлен из базы (изменение доступно только в «Базе водителей»)';
        } else {
            nameInput.value = '';
            status.className = 'hint-error';
            status.textContent = `✕ Табельный №${tabel} не зарегистрирован в «Базе водителей» — ввод заблокирован`;
        }
        updateSingleActiveBanner();
    }

    function autoFillGarageInfo() {
        const garage = document.getElementById('adminGarage').value.trim();
        const status = document.getElementById('garageFillStatus');

        if (!garage) {
            status.className = 'hint';
            status.textContent = '';
            updateSingleActiveBanner();
            return;
        }

        if (Object.prototype.hasOwnProperty.call(garagesMap, garage)) {
            const note = garagesMap[garage] ? ` (${garagesMap[garage]})` : '';
            status.className = 'hint';
            status.textContent = `✓ Самосвал Гар. №${garage}${note} найден в базе самосвалов`;
        } else {
            status.className = 'hint-error';
            status.textContent = `✕ Гаражный №${garage} не зарегистрирован в «Базе самосвалов» — ввод заблокирован`;
        }
        updateSingleActiveBanner();
    }

    function clearAddTripForm() {
        const savedDate = document.getElementById('adminDate').value;
        document.getElementById('adminTabel').value = '';
        document.getElementById('adminFullName').value = '';
        document.getElementById('adminGarage').value = '';
        document.getElementById('adminTrips').value = '';
        if (savedDate) {
            document.getElementById('adminDate').value = savedDate;
            document.getElementById('queueDate').value = savedDate;
        }
        document.getElementById('autoFillStatus').className = 'hint';
        document.getElementById('autoFillStatus').textContent = '';
        document.getElementById('garageFillStatus').className = 'hint';
        document.getElementById('garageFillStatus').textContent = '';
        updateSingleActiveBanner();
        document.getElementById('adminTabel').focus();
    }

    function addTripRecord(e) {
        e.preventDefault();
        hideFormMessages();

        const tabelInput = document.getElementById('adminTabel');
        const garageInput = document.getElementById('adminGarage');
        enforceDigitsOnly(tabelInput);
        enforceDigitsOnly(garageInput);

        const tabel = tabelInput.value.trim();
        const garage = garageInput.value.trim();
        const date = document.getElementById('adminDate').value;
        const shift = document.getElementById('adminShift').value;
        const trips = parseInt(document.getElementById('adminTrips').value, 10);

        if (!tabel) {
            alert('Табельный номер должен содержать только цифры.');
            tabelInput.focus();
            return;
        }

        if (!Object.prototype.hasOwnProperty.call(driversMap, tabel)) {
            const errorBox = document.getElementById('duplicateErrorAlert');
            errorBox.innerHTML = `❌ Ошибка: табельный №${escapeHtml(tabel)} не зарегистрирован в «Базе водителей». Сначала добавьте водителя во вкладке «База водителей».`;
            errorBox.classList.remove('hidden');
            tabelInput.focus();
            return;
        }

        if (!garage) {
            alert('Гаражный номер самосвала должен содержать только цифры.');
            garageInput.focus();
            return;
        }

        if (!Object.prototype.hasOwnProperty.call(garagesMap, garage)) {
            const errorBox = document.getElementById('duplicateErrorAlert');
            errorBox.innerHTML = `❌ Ошибка: гаражный №${escapeHtml(garage)} не зарегистрирован в «Базе самосвалов». Сначала добавьте самосвал во вкладке «База самосвалов».`;
            errorBox.classList.remove('hidden');
            garageInput.focus();
            return;
        }

        const fullName = driversMap[tabel];
        document.getElementById('adminFullName').value = fullName;

        const duplicate = tripsLog.find(item =>
            item.tabel === tabel &&
            item.date === date &&
            (item.garage || '') === garage
        );

        if (duplicate) {
            const errorBox = document.getElementById('duplicateErrorAlert');
            errorBox.innerHTML = `
                ❌ Ошибка: повторно уже зарегистрирован! Уже была регистрация этого самосвала (Гар. №${escapeHtml(garage)}) и водителя (Таб. №${escapeHtml(tabel)}, ${escapeHtml(fullName)}) на дату <strong>${formatDateRu(date)}</strong> (смена: ${escapeHtml(duplicate.shift)}, рейсов: ${duplicate.trips}). Запись не сохранена.
            `;
            errorBox.classList.remove('hidden');
            return;
        }

        const nowText = getNowFormatted();
        const author = currentOperator || 'Диспетчер';

        tripsLog.unshift({
            id: Date.now(),
            tabel,
            garage,
            date,
            shift,
            trips,
            createdBy: author,
            createdAt: nowText,
            isEdited: false,
            updatedBy: null,
            updatedAt: null,
            history: [
                {
                    action: 'Создано',
                    user: author,
                    at: nowText,
                    summary: `Рейсов: ${trips}, смена: ${shift}, дата: ${formatDateRu(date)}, гар. №${garage}, таб. №${tabel}`
                }
            ]
        });

        saveData();

        const toast = document.getElementById('saveToast');
        toast.textContent = `✓ Записано: ${fullName} (Таб. №${tabel}, Гар. №${garage}) — ${formatDateRu(date)} (${shift}): ${trips} рейс(ов). Дата ${formatDateRu(date)} сохранена для следующих записей.`;
        toast.classList.remove('hidden');

        clearAddTripForm();
    }

    function promptEditTripModal(id, containerId) {
        const item = tripsLog.find(rec => rec.id === id);
        if (!item) return;

        toggleActionConfirm(
            'edit',
            `trip_${id}`,
            `Изменить запись за ${formatDateRu(item.date)} (${item.trips} рейс.)?`,
            () => {
                document.getElementById('editTripId').value = item.id;
                document.getElementById('editTripTabel').value = item.tabel;
                document.getElementById('editTripGarage').value = item.garage || '';
                document.getElementById('editTripDate').value = item.date;
                document.getElementById('editTripShift').value = item.shift;
                document.getElementById('editTripTrips').value = item.trips;

                document.getElementById('editTripModal').classList.remove('hidden');
            },
            containerId
        );
    }

    function closeEditModal() {
        document.getElementById('editTripModal').classList.add('hidden');
    }

    function saveEditedTrip(e) {
        e.preventDefault();
        const id = Number(document.getElementById('editTripId').value);
        const item = tripsLog.find(rec => rec.id === id);
        if (!item) return;

        const editTabelInput = document.getElementById('editTripTabel');
        const editGarageInput = document.getElementById('editTripGarage');
        enforceDigitsOnly(editTabelInput);
        enforceDigitsOnly(editGarageInput);

        const newTabel = editTabelInput.value.trim();
        const newGarage = editGarageInput.value.trim();
        const newDate = document.getElementById('editTripDate').value;
        const newShift = document.getElementById('editTripShift').value;
        const newTrips = parseInt(document.getElementById('editTripTrips').value, 10);

        if (!newTabel || !newGarage) {
            alert('Табельный и гаражный номера должны содержать только цифры.');
            return;
        }

        if (!Object.prototype.hasOwnProperty.call(driversMap, newTabel)) {
            alert(`Ошибка: табельный №${newTabel} не зарегистрирован в «Базе водителей». Сначала добавьте водителя во вкладке «База водителей».`);
            return;
        }

        if (!Object.prototype.hasOwnProperty.call(garagesMap, newGarage)) {
            alert(`Ошибка: гаражный №${newGarage} не зарегистрирован в «Базе самосвалов». Сначала добавьте самосвал во вкладке «База самосвалов».`);
            return;
        }

        const duplicateOther = tripsLog.find(rec =>
            rec.id !== id &&
            rec.tabel === newTabel &&
            rec.date === newDate &&
            (rec.garage || '') === newGarage
        );

        if (duplicateOther) {
            alert(`Ошибка: запись для табеля №${newTabel}, самосвала Гар. №${newGarage} на дату ${formatDateRu(newDate)} уже существует.`);
            return;
        }

        const changes = [];
        if (item.trips !== newTrips) changes.push(`рейсы: ${item.trips} → ${newTrips}`);
        if (item.shift !== newShift) changes.push(`смена: ${item.shift} → ${newShift}`);
        if (item.date !== newDate) changes.push(`дата: ${formatDateRu(item.date)} → ${formatDateRu(newDate)}`);
        if ((item.garage || '') !== newGarage) changes.push(`гар. №: ${item.garage || '—'} → ${newGarage}`);
        if (item.tabel !== newTabel) changes.push(`таб. №: ${item.tabel} → ${newTabel}`);

        if (changes.length === 0) {
            closeEditModal();
            return;
        }

        const nowText = getNowFormatted();
        const editor = currentOperator || 'Диспетчер';

        item.tabel = newTabel;
        item.garage = newGarage;
        item.date = newDate;
        item.shift = newShift;
        item.trips = newTrips;
        item.isEdited = true;
        item.updatedBy = editor;
        item.updatedAt = nowText;

        if (!Array.isArray(item.history)) item.history = [];
        item.history.unshift({
            action: 'Изменено',
            user: editor,
            at: nowText,
            summary: changes.join('; ')
        });

        saveData();
        closeEditModal();
        renderAdminTable();
    }

    function openHistoryModal(id) {
        const item = tripsLog.find(rec => rec.id === id);
        if (!item) return;

        const driverName = driversMap[item.tabel] || 'Не указан';
        const container = document.getElementById('historyModalContent');

        let html = `
            <div style="margin-bottom: 14px; font-size: 0.9rem; color: var(--text-muted);">
                Водитель: <strong style="color:var(--text);">${escapeHtml(driverName)}</strong> (Таб. №${escapeHtml(item.tabel)}, Гар. №${escapeHtml(item.garage || '—')})<br>
                Дата рейсов: <strong style="color:var(--text);">${formatDateRu(item.date)}</strong> (${escapeHtml(item.shift)})
            </div>
        `;

        const entries = Array.isArray(item.history) && item.history.length > 0
            ? item.history
            : [{
                action: item.isEdited ? 'Изменено' : 'Создано',
                user: item.updatedBy || item.createdBy || 'Диспетчер',
                at: item.updatedAt || item.createdAt || 'Дата не зафиксирована',
                summary: `Рейсов: ${item.trips}`
            }];

        entries.forEach(ev => {
            html += `
                <div class="audit-item">
                    <div><strong>${escapeHtml(ev.action)}</strong> — ${escapeHtml(ev.at)}</div>
                    <div style="margin-top:3px;">Кем: <strong>${escapeHtml(ev.user)}</strong></div>
                    <div style="margin-top:4px; color:var(--text-muted);">${escapeHtml(ev.summary)}</div>
                </div>
            `;
        });

        container.innerHTML = html;
        document.getElementById('historyModal').classList.remove('hidden');
    }

    function closeHistoryModal() {
        document.getElementById('historyModal').classList.add('hidden');
    }

    function promptDeleteTrip(id, containerId) {
        const item = tripsLog.find(rec => rec.id === id);
        const info = item ? `запись за ${formatDateRu(item.date)} (${item.trips} рейс.)` : 'эту запись';

        toggleActionConfirm(
            'delete',
            `trip_${id}`,
            `Удалить ${info}?`,
            () => {
                tripsLog = tripsLog.filter(rec => rec.id !== id);
                saveData();
                renderAdminTable();
            },
            containerId
        );
    }

    function resetAdminFilters() {
        clearPendingActionConfirm();
        document.getElementById('adminFilterTabel').value = '';
        document.getElementById('adminFilterGarage').value = '';
        document.getElementById('adminFilterDate').value = '';
        document.getElementById('adminFilterShift').value = 'all';
        renderAdminTable();
    }

    function renderAdminTable() {
        const tbody = document.getElementById('adminTripsTableBody');
        const filterTabel = document.getElementById('adminFilterTabel').value.toLowerCase().trim();
        const filterGarage = document.getElementById('adminFilterGarage').value.toLowerCase().trim();
        const filterDate = document.getElementById('adminFilterDate').value;
        const filterShift = document.getElementById('adminFilterShift').value;

        tbody.innerHTML = '';

        const filtered = tripsLog.filter(item => {
            const name = (driversMap[item.tabel] || '').toLowerCase();
            const garage = (item.garage || '').toLowerCase();
            const matchesTabelOrName =
                !filterTabel ||
                item.tabel.toLowerCase().includes(filterTabel) ||
                name.includes(filterTabel);
            const matchesGarage = !filterGarage || garage.includes(filterGarage);
            const matchesDate = !filterDate || item.date === filterDate;
            const matchesShift = filterShift === 'all' || item.shift === filterShift;
            return matchesTabelOrName && matchesGarage && matchesDate && matchesShift;
        });

        let tripsSum = 0;

        if (filtered.length === 0) {
            tbody.innerHTML = '<tr><td colspan="4" style="text-align:center; color:var(--text-muted);">Записи по выбранным фильтрам не найдены</td></tr>';
        } else {
            filtered.forEach(item => {
                tripsSum += item.trips;
                const boxId = `tripConfirm_${item.id}`;
                const tr = document.createElement('tr');
                const shiftClass = item.shift === 'День' ? 'shift-day' : 'shift-night';
                const creator = escapeHtml(item.createdBy || 'Диспетчер');
                const editedBlock = item.isEdited
                    ? `<div><span class="edited-badge">✏️ Изменено</span></div>
                       <div class="audit-meta">
                           Создал: <strong>${creator}</strong><br>
                           Изменил: <strong>${escapeHtml(item.updatedBy || 'Диспетчер')}</strong> (${escapeHtml(item.updatedAt || '')})
                       </div>`
                    : `<div class="audit-meta">Создал: <strong>${creator}</strong>${item.createdAt ? `<br>${escapeHtml(item.createdAt)}` : ''}</div>`;

                tr.innerHTML = `
                    <td>${formatDateRu(item.date)}<br><span class="${shiftClass}">${escapeHtml(item.shift)}</span></td>
                    <td>
                        <span class="garage-tag garage-tag-lg">Гар. №${escapeHtml(item.garage || '—')}</span>
                        <div style="margin-top:5px;"><strong>№${escapeHtml(item.tabel)}</strong> — ${escapeHtml(driversMap[item.tabel] || 'Удалён из базы')}</div>
                    </td>
                    <td>
                        <strong style="font-size:1.15rem; color:var(--primary);">${item.trips}</strong>
                        ${editedBlock}
                    </td>
                    <td style="text-align:right;">
                        <div style="white-space:nowrap;">
                            <button class="edit-btn" onclick="promptEditTripModal(${item.id}, '${boxId}')">Изменить</button>
                            <button class="history-btn" onclick="openHistoryModal(${item.id})">История</button>
                            <button class="danger" onclick="promptDeleteTrip(${item.id}, '${boxId}')">Удалить</button>
                        </div>
                        <div id="${boxId}" class="hidden"></div>
                    </td>
                `;
                tbody.appendChild(tr);
                if (pendingActionConfirm && pendingActionConfirm.containerId === boxId) {
                    renderCurrentConfirmContainer(boxId);
                }
            });
        }

        document.getElementById('adminFilteredCount').textContent = filtered.length;
        document.getElementById('adminFilteredTripsSum').textContent = tripsSum;
    }

    // =========================================================================
    // ВОПРОСЫ ВОДИТЕЛЕЙ И ОТВЕТЫ ДИСПЕТЧЕРА
    // =========================================================================
    function updateUnansweredBadge() {
        const count = questionsLog.filter(q => !q.answer).length;
        const badge = document.getElementById('unansweredBadge');
        if (badge) {
            badge.textContent = count > 0 ? `(${count})` : '';
        }
    }

    function submitDriverQuestion(e) {
        e.preventDefault();
        const qTabelInput = document.getElementById('questionTabelInput');
        enforceDigitsOnly(qTabelInput);
        const tabel = qTabelInput.value.trim();
        const text = document.getElementById('questionTextInput').value.trim();

        if (!tabel || !text) return;

        questionsLog.unshift({
            id: Date.now(),
            tabel,
            question: text,
            createdAt: getNowFormatted(),
            answer: '',
            answeredBy: null,
            answeredAt: null
        });

        saveData();

        document.getElementById('questionTextInput').value = '';
        const toast = document.getElementById('driverQuestionToast');
        toast.textContent = `✓ Ваш вопрос по табельному №${tabel} отправлен диспетчеру.`;
        toast.classList.remove('hidden');

        checkDriverQuestionsByTabel();
        if (isAdminLoggedIn) {
            renderAdminQuestions();
        }
    }

    function checkDriverQuestionsByTabel() {
        const tabel = document.getElementById('questionTabelInput').value.trim();
        const wrapper = document.getElementById('driverQuestionsListWrapper');
        const list = document.getElementById('driverQuestionsList');

        if (!tabel) {
            wrapper.classList.add('hidden');
            return;
        }

        const myQuestions = questionsLog.filter(q => q.tabel === tabel);
        if (myQuestions.length === 0) {
            wrapper.classList.add('hidden');
            return;
        }

        wrapper.classList.remove('hidden');
        list.innerHTML = '';

        myQuestions.forEach(q => {
            const card = document.createElement('div');
            card.className = 'question-card';
            const statusBadge = q.answer
                ? '<span class="status-answered">Есть ответ</span>'
                : '<span class="status-pending">Ожидает ответа</span>';

            const answerHtml = q.answer
                ? `<div class="answer-box">
                       <div class="answer-box-meta">Ответ диспетчера (${escapeHtml(q.answeredAt || '')}):</div>
                       <div style="white-space:pre-wrap;">${escapeHtml(q.answer)}</div>
                   </div>`
                : '';

            card.innerHTML = `
                <div class="question-header">
                    <span style="font-size:0.82rem; color:var(--text-muted);">Табель №${escapeHtml(q.tabel)} • ${escapeHtml(q.createdAt)}</span>
                    ${statusBadge}
                </div>
                <div class="question-text">${escapeHtml(q.question)}</div>
                ${answerHtml}
            `;
            list.appendChild(card);
        });
    }

    function saveAnswerToQuestion(id) {
        const q = questionsLog.find(item => item.id === id);
        if (!q) return;

        const input = document.getElementById(`answerInput_${id}`);
        const answerText = input ? input.value.trim() : '';
        if (!answerText) {
            alert('Введите текст ответа перед сохранением.');
            return;
        }

        q.answer = answerText;
        q.answeredBy = currentOperator || 'Диспетчер';
        q.answeredAt = getNowFormatted();

        saveData();
        renderAdminQuestions();
    }

    function promptDeleteQuestion(id, containerId) {
        toggleActionConfirm(
            'delete',
            `question_${id}`,
            'Удалить этот вопрос?',
            () => {
                questionsLog = questionsLog.filter(item => item.id !== id);
                saveData();
                renderAdminQuestions();
            },
            containerId
        );
    }

    function renderAdminQuestions() {
        const container = document.getElementById('adminQuestionsList');
        if (!container) return;

        const query = document.getElementById('adminFilterQuestionsText').value.toLowerCase().trim();
        const statusFilter = document.getElementById('adminFilterQuestionsStatus').value;

        const filtered = questionsLog.filter(q => {
            const driverName = (driversMap[q.tabel] || '').toLowerCase();
            const matchesText =
                !query ||
                q.tabel.toLowerCase().includes(query) ||
                driverName.includes(query) ||
                q.question.toLowerCase().includes(query) ||
                (q.answer && q.answer.toLowerCase().includes(query));

            const matchesStatus =
                statusFilter === 'all' ||
                (statusFilter === 'pending' && !q.answer) ||
                (statusFilter === 'answered' && !!q.answer);

            return matchesText && matchesStatus;
        });

        container.innerHTML = '';

        if (filtered.length === 0) {
            container.innerHTML = '<div style="text-align:center; color:var(--text-muted); padding: 20px;">Вопросов не найдено</div>';
            return;
        }

        filtered.forEach(q => {
            const boxId = `questionConfirm_${q.id}`;
            const driverName = driversMap[q.tabel] ? ` — ${driversMap[q.tabel]}` : ' (не в базе водителей)';
            const statusBadge = q.answer
                ? '<span class="status-answered">Отвечено</span>'
                : '<span class="status-pending">Новый вопрос</span>';

            const existingAnswerMeta = q.answer
                ? `<div class="audit-meta" style="margin-bottom:6px;">Ответил: <strong>${escapeHtml(q.answeredBy || 'Диспетчер')}</strong> (${escapeHtml(q.answeredAt || '')})</div>`
                : '';

            const card = document.createElement('div');
            card.className = 'question-card';
            card.innerHTML = `
                <div class="question-header">
                    <div>
                        <strong>Табель №${escapeHtml(q.tabel)}${escapeHtml(driverName)}</strong>
                        <div style="font-size:0.8rem; color:var(--text-muted);">${escapeHtml(q.createdAt)}</div>
                    </div>
                    <div>${statusBadge}</div>
                </div>
                <div class="question-text">${escapeHtml(q.question)}</div>
                ${existingAnswerMeta}
                <div class="form-group" style="margin-bottom:8px;">
                    <textarea id="answerInput_${q.id}" placeholder="Напишите ваш ответ водителю...">${escapeHtml(q.answer || '')}</textarea>
                </div>
                <div style="display:flex; gap:8px; flex-wrap:wrap; justify-content:flex-end;">
                    <button class="edit-btn" style="padding:8px 14px;" onclick="saveAnswerToQuestion(${q.id})">Сохранить ответ</button>
                    <button class="danger" style="padding:8px 14px;" onclick="promptDeleteQuestion(${q.id}, '${boxId}')">Удалить</button>
                </div>
                <div id="${boxId}" class="hidden"></div>
            `;
            container.appendChild(card);
            if (pendingActionConfirm && pendingActionConfirm.containerId === boxId) {
                renderCurrentConfirmContainer(boxId);
            }
        });
    }

    // =========================================================================
    // ПОИСК ДЛЯ ВОДИТЕЛЕЙ (По табельному номеру и/или гаражному номеру)
    // =========================================================================
    function searchDriverTrips() {
        const searchTabelInput = document.getElementById('searchTabelInput');
        const searchGarageInput = document.getElementById('searchGarageInput');
        enforceDigitsOnly(searchTabelInput);
        enforceDigitsOnly(searchGarageInput);

        const tabel = searchTabelInput.value.trim();
        const garage = searchGarageInput.value.trim();

        if (!tabel && !garage) {
            alert('Введите табельный номер или гаражный номер самосвала');
            return;
        }

        if (tabel && !garage && !driversMap[tabel]) {
            const hasTripByTabel = tripsLog.some(item => item.tabel === tabel);
            if (!hasTripByTabel) {
                alert('Водитель с таким табельным номером не найден.');
                document.getElementById('driverResultsSection').classList.add('hidden');
                return;
            }
        }

        currentSearch = { tabel, garage };

        if (tabel) {
            document.getElementById('questionTabelInput').value = tabel;
            checkDriverQuestionsByTabel();
        }

        let summaryText = '';
        if (tabel && driversMap[tabel]) {
            summaryText = driversMap[tabel];
        } else if (tabel) {
            summaryText = `Табель №${tabel}`;
        } else if (garage) {
            summaryText = `Самосвал — Гаражный №${garage}`;
        }

        const paramsParts = [];
        if (tabel) paramsParts.push(`Таб. №${tabel}`);
        if (garage) paramsParts.push(`Гар. №${garage}`);

        document.getElementById('foundDriverSummary').textContent = summaryText;
        document.getElementById('foundSearchParams').textContent = paramsParts.join(' • ');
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

        const filterDate = document.getElementById('filterDate').value;
        const filterShift = document.getElementById('filterShift').value;
        const tbody = document.getElementById('driverTripsTableBody');

        const driverRecords = tripsLog.filter(item => {
            const matchTabel = !tabel || item.tabel === tabel;
            const matchGarage = !garage || (item.garage || '') === garage;
            const matchDate = !filterDate || item.date === filterDate;
            const matchShift = filterShift === 'all' || item.shift === filterShift;
            return matchTabel && matchGarage && matchDate && matchShift;
        });

        tbody.innerHTML = '';
        let totalTrips = 0;

        if (driverRecords.length === 0) {
            tbody.innerHTML = '<tr><td colspan="5" style="text-align:center; color:var(--text-muted);">За выбранный период рейсов не найдено</td></tr>';
        } else {
            driverRecords.forEach(rec => {
                totalTrips += rec.trips;
                const shiftClass = rec.shift === 'День' ? 'shift-day' : 'shift-night';
                const driverName = driversMap[rec.tabel] || 'Не указан';
                const editedMark = rec.isEdited
                    ? `<br><span class="edited-badge">Изменено${rec.updatedAt ? ` (${rec.updatedAt.split(' в ')[0]})` : ''}</span>`
                    : '';

                const tr = document.createElement('tr');
                tr.innerHTML = `
                    <td>${formatDateRu(rec.date)}${editedMark}</td>
                    <td class="${shiftClass}">${rec.shift === 'День' ? '☀️ День' : '🌙 Ночь'}</td>
                    <td><span class="garage-tag garage-tag-lg">№${escapeHtml(rec.garage || '—')}</span></td>
                    <td>${escapeHtml(driverName)} <span style="color:var(--text-muted);">(№${escapeHtml(rec.tabel)})</span></td>
                    <td><strong>${rec.trips}</strong></td>
                `;
                tbody.appendChild(tr);
            });
        }

        document.getElementById('totalShiftsCount').textContent = driverRecords.length;
        document.getElementById('totalTripsSum').textContent = totalTrips;
    }

    function formatDateRu(dateStr) {
        if (!dateStr) return '';
        const [y, m, d] = dateStr.split('-');
        return `${d}.${m}.${y}`;
    }

    // =========================================================================
    // ИНИЦИАЛИЗАЦИЯ ПРИ ЗАГРУЗКЕ СТРАНИЦЫ
    // =========================================================================
    normalizeGaragesOrder();
    setInitialDates();
    updateUnansweredBadge();
    updateSingleActiveBanner();

    if (isAdminLoggedIn && currentOperator) {
        saveSessionState(true, currentOperator);
        enterAdminMode(currentOperator);
    } else {
        goToHomePage();
    }
</script>

</body>
</html>
