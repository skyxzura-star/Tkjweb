<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portal Kelas Online</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        .header {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 30px;
            text-align: center;
            color: white;
            margin-bottom: 30px;
            border: 1px solid rgba(255, 255, 255, 0.2);
        }

        .header h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
            text-shadow: 0 4px 8px rgba(0,0,0,0.3);
        }

        .header p {
            font-size: 1.2em;
            opacity: 0.9;
        }

        .nav-tabs {
            display: flex;
            justify-content: center;
            margin-bottom: 30px;
            flex-wrap: wrap;
            gap: 10px;
        }

        .nav-tab {
            background: rgba(255, 255, 255, 0.2);
            border: none;
            color: white;
            padding: 15px 30px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: 600;
            transition: all 0.3s ease;
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.3);
        }

        .nav-tab:hover {
            background: rgba(255, 255, 255, 0.3);
            transform: translateY(-2px);
            box-shadow: 0 10px 20px rgba(0,0,0,0.2);
        }

        .nav-tab.active {
            background: linear-gradient(45deg, #ff6b6b, #ffd93d);
            color: #333;
            transform: scale(1.05);
        }

        .content-section {
            display: none;
            animation: fadeIn 0.5s ease;
        }

        .content-section.active {
            display: block;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .card-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 25px;
            margin-bottom: 30px;
        }

        .card {
            background: rgba(255, 255, 255, 0.95);
            border-radius: 20px;
            padding: 25px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.1);
            transition: all 0.3s ease;
            border: 1px solid rgba(255, 255, 255, 0.5);
        }

        .card:hover {
            transform: translateY(-10px);
            box-shadow: 0 25px 50px rgba(0,0,0,0.15);
        }

        .card h3 {
            color: #333;
            margin-bottom: 15px;
            font-size: 1.3em;
            border-bottom: 3px solid #667eea;
            padding-bottom: 10px;
        }

        .stat-card {
            text-align: center;
            background: linear-gradient(45deg, #ff6b6b, #ffd93d);
            color: white;
        }

        .stat-number {
            font-size: 3em;
            font-weight: bold;
            margin: 10px 0;
            text-shadow: 0 2px 4px rgba(0,0,0,0.3);
        }

        .student-list, .assignment-list, .material-list {
            max-height: 400px;
            overflow-y: auto;
        }

        .list-item {
            display: flex;
            justify-content: between;
            align-items: center;
            padding: 15px;
            margin: 10px 0;
            background: #f8f9fa;
            border-radius: 10px;
            transition: all 0.3s ease;
            border-left: 4px solid #667eea;
        }

        .list-item:hover {
            background: #e9ecef;
            transform: translateX(5px);
        }

        .student-avatar {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background: linear-gradient(45deg, #667eea, #764ba2);
            color: white;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            margin-right: 15px;
        }

        .btn {
            background: linear-gradient(45deg, #667eea, #764ba2);
            color: white;
            border: none;
            padding: 12px 25px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 14px;
            font-weight: 600;
            transition: all 0.3s ease;
            margin: 5px;
        }

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 20px rgba(102, 126, 234, 0.3);
        }

        .btn-success {
            background: linear-gradient(45deg, #28a745, #20c997);
        }

        .btn-danger {
            background: linear-gradient(45deg, #dc3545, #fd7e14);
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
            color: #333;
        }

        .form-control {
            width: 100%;
            padding: 12px;
            border: 2px solid #ddd;
            border-radius: 10px;
            font-size: 16px;
            transition: all 0.3s ease;
        }

        .form-control:focus {
            border-color: #667eea;
            outline: none;
            box-shadow: 0 0 10px rgba(102, 126, 234, 0.2);
        }

        .assignment-status {
            padding: 5px 12px;
            border-radius: 15px;
            font-size: 12px;
            font-weight: bold;
            margin-left: auto;
        }

        .status-pending {
            background: #fff3cd;
            color: #856404;
        }

        .status-completed {
            background: #d4edda;
            color: #155724;
        }

        .status-overdue {
            background: #f8d7da;
            color: #721c24;
        }

        .modal {
            display: none;
            position: fixed;
            z-index: 1000;
            left: 0;
            top: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.5);
            backdrop-filter: blur(5px);
        }

        .modal-content {
            background: white;
            margin: 10% auto;
            padding: 30px;
            border-radius: 20px;
            width: 90%;
            max-width: 500px;
            position: relative;
            animation: slideDown 0.3s ease;
        }

        @keyframes slideDown {
            from { opacity: 0; transform: translateY(-50px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .close {
            position: absolute;
            right: 20px;
            top: 20px;
            font-size: 30px;
            cursor: pointer;
            color: #aaa;
        }

        .close:hover {
            color: #333;
        }

        .calendar {
            background: white;
            border-radius: 15px;
            padding: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
        }

        .calendar-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }

        .calendar-grid {
            display: grid;
            grid-template-columns: repeat(7, 1fr);
            gap: 10px;
            text-align: center;
        }

        .calendar-day {
            padding: 10px;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .calendar-day:hover {
            background: #667eea;
            color: white;
        }

        .calendar-day.today {
            background: linear-gradient(45deg, #ff6b6b, #ffd93d);
            color: white;
            font-weight: bold;
        }

        @media (max-width: 768px) {
            .nav-tabs {
                flex-direction: column;
                align-items: center;
            }

            .nav-tab {
                width: 100%;
                max-width: 200px;
            }

            .card-grid {
                grid-template-columns: 1fr;
            }

            .header h1 {
                font-size: 2em;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🎓 Portal Kelas Online</h1>
            <p>Kelas XII IPA 1 - Tahun Ajaran 2024/2025</p>
        </div>

        <div class="nav-tabs">
            <button class="nav-tab active" onclick="showSection('dashboard')">📊 Dashboard</button>
            <button class="nav-tab" onclick="showSection('students')">👥 Siswa</button>
            <button class="nav-tab" onclick="showSection('materials')">📚 Materi</button>
            <button class="nav-tab" onclick="showSection('assignments')">📝 Tugas</button>
            <button class="nav-tab" onclick="showSection('calendar')">📅 Kalender</button>
        </div>

        <!-- Dashboard Section -->
        <div id="dashboard" class="content-section active">
            <div class="card-grid">
                <div class="card stat-card">
                    <h3>Total Siswa</h3>
                    <div class="stat-number">33</div>
                    <p>Siswa Aktif</p>
                </div>
                <div class="card stat-card">
                    <h3>Materi Tersedia</h3>
                    <div class="stat-number">18</div>
                    <p>Modul Pembelajaran</p>
                </div>
                <div class="card stat-card">
                    <h3>Tugas Aktif</h3>
                    <div class="stat-number">5</div>
                    <p>Belum Deadline</p>
                </div>
            </div>

            <div class="card-grid">
                <div class="card">
                    <h3>📈 Statistik Kelas</h3>
                    <p><strong>Rata-rata Nilai:</strong> 85.5</p>
                    <p><strong>Kehadiran:</strong> 92%</p>
                    <p><strong>Tugas Selesai:</strong> 88%</p>
                    <button class="btn">Lihat Detail</button>
                </div>
                <div class="card">
                    <h3>🔔 Pengumuman Terbaru</h3>
                    <p><strong>Ujian Tengah Semester</strong><br>
                    Akan dilaksanakan pada tanggal 25 Agustus 2025</p>
                    <p><strong>Libur Nasional</strong><br>
                    17 Agustus - Hari Kemerdekaan RI</p>
                    <button class="btn">Tambah Pengumuman</button>
                </div>
            </div>
        </div>

        <!-- Students Section -->
        <div id="students" class="content-section">
            <div class="card">
                <h3>👥 Daftar Siswa</h3>
                <button class="btn btn-success" onclick="openModal('studentModal')">+ Tambah Siswa</button>
                <div class="student-list" id="studentList">
                    <!-- Students will be rendered here dynamically -->
                </div>
            </div>
        </div>

        <!-- Materials Section -->
        <div id="materials" class="content-section">
            <div class="card">
                <h3>📚 Materi Pembelajaran</h3>
                <button class="btn btn-success" onclick="openModal('materialModal')">+ Tambah Materi</button>
                <div class="material-list" id="materialList">
                    <!-- Materials will be rendered here dynamically -->
                </div>
            </div>
        </div>

        <!-- Assignments Section -->
        <div id="assignments" class="content-section">
            <div class="card">
                <h3>📝 Daftar Tugas</h3>
                <button class="btn btn-success" onclick="openModal('assignmentModal')">+ Tambah Tugas</button>
                <div class="assignment-list" id="assignmentList">
                    <!-- Assignments will be rendered here dynamically -->
                </div>
            </div>
        </div>

        <!-- Calendar Section -->
        <div id="calendar" class="content-section">
            <div class="calendar">
                <div class="calendar-header">
                    <button class="btn" onclick="previousMonth()">‹ Sebelumnya</button>
                    <h3 id="monthYear">Agustus 2025</h3>
                    <button class="btn" onclick="nextMonth()">Selanjutnya ›</button>
                </div>
                <div class="calendar-grid">
                    <div style="font-weight: bold; color: #666;">Min</div>
                    <div style="font-weight: bold; color: #666;">Sen</div>
                    <div style="font-weight: bold; color: #666;">Sel</div>
                    <div style="font-weight: bold; color: #666;">Rab</div>
                    <div style="font-weight: bold; color: #666;">Kam</div>
                    <div style="font-weight: bold; color: #666;">Jum</div>
                    <div style="font-weight: bold; color: #666;">Sab</div>
                    
                    <div class="calendar-day"></div>
                    <div class="calendar-day"></div>
                    <div class="calendar-day"></div>
                    <div class="calendar-day"></div>
                    <div class="calendar-day">1</div>
                    <div class="calendar-day">2</div>
                    <div class="calendar-day">3</div>
                    <div class="calendar-day">4</div>
                    <div class="calendar-day">5</div>
                    <div class="calendar-day">6</div>
                    <div class="calendar-day">7</div>
                    <div class="calendar-day">8</div>
                    <div class="calendar-day">9</div>
                    <div class="calendar-day">10</div>
                    <div class="calendar-day">11</div>
                    <div class="calendar-day">12</div>
                    <div class="calendar-day">13</div>
                    <div class="calendar-day">14</div>
                    <div class="calendar-day">15</div>
                    <div class="calendar-day">16</div>
                    <div class="calendar-day">17</div>
                    <div class="calendar-day">18</div>
                    <div class="calendar-day">19</div>
                    <div class="calendar-day today">20</div>
                    <div class="calendar-day">21</div>
                    <div class="calendar-day">22</div>
                    <div class="calendar-day">23</div>
                    <div class="calendar-day">24</div>
                    <div class="calendar-day">25</div>
                    <div class="calendar-day">26</div>
                    <div class="calendar-day">27</div>
                    <div class="calendar-day">28</div>
                    <div class="calendar-day">29</div>
                    <div class="calendar-day">30</div>
                    <div class="calendar-day">31</div>
                </div>
            </div>
        </div>
    </div>

    <!-- Modals -->
    <div id="studentModal" class="modal">
        <div class="modal-content">
            <span class="close" onclick="closeModal('studentModal')">&times;</span>
            <h3>Tambah Siswa Baru</h3>
            <div class="form-group">
                <label>Nama Lengkap:</label>
                <input type="text" id="studentName" class="form-control" placeholder="Masukkan nama lengkap">
            </div>
            <div class="form-group">
                <label>NISN:</label>
                <input type="text" id="studentNisn" class="form-control" placeholder="Masukkan NISN">
            </div>
            <div class="form-group">
                <label>Email:</label>
                <input type="email" id="studentEmail" class="form-control" placeholder="Masukkan email">
            </div>
            <div class="form-group">
                <label>Status:</label>
                <select id="studentStatus" class="form-control">
                    <option value="Aktif">Aktif</option>
                    <option value="Izin">Izin</option>
                    <option value="Sakit">Sakit</option>
                </select>
            </div>
            <button class="btn btn-success" onclick="saveStudent()">Simpan</button>
            <button class="btn btn-danger" onclick="closeModal('studentModal')">Batal</button>
        </div>
    </div>

    <div id="materialModal" class="modal">
        <div class="modal-content">
            <span class="close" onclick="closeModal('materialModal')">&times;</span>
            <h3>Tambah Materi Baru</h3>
            <div class="form-group">
                <label>Judul Materi:</label>
                <input type="text" id="materialTitle" class="form-control" placeholder="Masukkan judul materi">
            </div>
            <div class="form-group">
                <label>Mata Pelajaran:</label>
                <select id="materialSubject" class="form-control">
                    <option>Matematika</option>
                    <option>Fisika</option>
                    <option>Kimia</option>
                    <option>Biologi</option>
                </select>
            </div>
            <div class="form-group">
                <label>Deskripsi:</label>
                <textarea id="materialDescription" class="form-control" rows="4" placeholder="Deskripsi materi"></textarea>
            </div>
            <button class="btn btn-success" onclick="saveMaterial()">Simpan</button>
            <button class="btn btn-danger" onclick="closeModal('materialModal')">Batal</button>
        </div>
    </div>

    <div id="assignmentModal" class="modal">
        <div class="modal-content">
            <span class="close" onclick="closeModal('assignmentModal')">&times;</span>
            <h3>Tambah Tugas Baru</h3>
            <div class="form-group">
                <label>Judul Tugas:</label>
                <input type="text" id="assignmentTitle" class="form-control" placeholder="Masukkan judul tugas">
            </div>
            <div class="form-group">
                <label>Mata Pelajaran:</label>
                <select id="assignmentSubject" class="form-control">
                    <option>Matematika</option>
                    <option>Fisika</option>
                    <option>Kimia</option>
                    <option>Biologi</option>
                </select>
            </div>
            <div class="form-group">
                <label>Deadline:</label>
                <input type="date" id="assignmentDeadline" class="form-control">
            </div>
            <div class="form-group">
                <label>Deskripsi:</label>
                <textarea id="assignmentDescription" class="form-control" rows="4" placeholder="Deskripsi tugas"></textarea>
            </div>
            <button class="btn btn-success" onclick="saveAssignment()">Simpan</button>
            <button class="btn btn-danger" onclick="closeModal('assignmentModal')">Batal</button>
        </div>
    </div>

    <script>
        // Navigation functionality
        function showSection(sectionId) {
            // Hide all sections
            document.querySelectorAll('.content-section').forEach(section => {
                section.classList.remove('active');
            });
            
            // Remove active class from all tabs
            document.querySelectorAll('.nav-tab').forEach(tab => {
                tab.classList.remove('active');
            });
            
            // Show selected section
            document.getElementById(sectionId).classL
