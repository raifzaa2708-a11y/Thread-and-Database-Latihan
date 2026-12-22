# Thread-and-Database-Latihan
F1D02510107-TUGAS PBO
Bahasa Pemrograman: Java.
Tampilan (GUI): Java Swing (javax.swing.*) dan AWT (java.awt.*).
Penghubung Database: JDBC (Java Database Connectivity) menggunakan java.sql.*.
Database: MySQL (lokal via XAMPP, nama database: belajar, tabel: students).
Komponen GUI: JFrame, JPanel, JLabel, JTextField, JButton, JTable, DefaultTableModel, JScrollPane, dan JOptionPane.
Layout: BorderLayout (atas, tengah, bawah) dan GridLayout (label dan kolom input).
Event Handling: ActionListener dengan lambda expression (e -> ...) untuk tombol Add, Delete, dan Refresh.
Operasi Database (CRUD):
DriverManager.getConnection() untuk membuka koneksi.
Statement dan ResultSet untuk menampilkan data (SELECT).
PreparedStatement untuk menambah (INSERT) dan menghapus (DELETE) data.
Error Handling: try-with-resources dan catch (SQLException e).
