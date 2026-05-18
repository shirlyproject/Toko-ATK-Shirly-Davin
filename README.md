<?php
header('Content-Type: application/json');
require 'koneksi.php';

 $action = isset($_GET['action']) ? $_GET['action'] : '';
 $method = $_SERVER['REQUEST_METHOD'];

// 1. AMBIL SEMUA PRODUK
if ($action === 'get_products' && $method === 'GET') {
    $stmt = $conn->query("SELECT * FROM products ORDER BY id DESC");
    echo json_encode($stmt->fetchAll());
    exit;
}

// 2. TAMBAH PRODUK BARU
if ($action === 'add_product' && $method === 'POST') {
    $data = json_decode(file_get_contents("php://input"), true);
    
    if(!isset($data['code']) || !isset($data['name']) || !isset($data['price'])) {
        echo json_encode(['status' => 'error', 'message' => 'Data tidak lengkap']);
        exit;
    }

    $sql = "INSERT INTO products (code, name, category, price, stock) VALUES (?, ?, ?, ?, ?)";
    $stmt = $conn->prepare($sql);
    
    try {
        $stmt->execute([$data['code'], $data['name'], $data['category'], $data['price'], $data['stock']]);
        echo json_encode(['status' => 'success', 'message' => 'Produk berhasil disimpan']);
    } catch (PDOException $e) {
        echo json_encode(['status' => 'error', 'message' => $e->getMessage()]);
    }
    exit;
}

// 3. PROSES TRANSAKSI (CHECKOUT)
if ($action === 'checkout' && $method === 'POST') {
    $data = json_decode(file_get_contents("php://input"), true);
    
    // Mulai Transaksi Database
    try {
        $conn->beginTransaction();

        // A. Simpan ke tabel transactions (Header)
        $trxCode = 'TRX-' . time();
        $sqlTrx = "INSERT INTO transactions (transaction_code, total_amount, paid_amount, change_amount, transaction_date) VALUES (?, ?, ?, ?, NOW())";
        $stmtTrx = $conn->prepare($sqlTrx);
        $stmtTrx->execute([$trxCode, $data['total'], $data['paid'], $data['change']]);
        
        $transactionId = $conn->lastInsertId();

        // B. Simpan ke tabel transaction_items (Detail) & Kurangi Stok
        $sqlItem = "INSERT INTO transaction_items (transaction_id, product_id, quantity, unit_price, subtotal) VALUES (?, ?, ?, ?, ?)";
        $stmtItem = $conn->prepare($sqlItem);
        
        $sqlUpdateStock = "UPDATE products SET stock = stock - ? WHERE id = ?";
        $stmtStock = $conn->prepare($sqlUpdateStock);

        foreach ($data['items'] as $item) {
            $subtotal = $item['price'] * $item['qty'];
            
            // Insert detail item
            $stmtItem->execute([$transactionId, $item['id'], $item['qty'], $item['price'], $subtotal]);
            
            // Kurangi stok
            $stmtStock->execute([$item['qty'], $item['id']]);
        }

        $conn->commit();
        echo json_encode(['status' => 'success', 'message' => 'Transaksi Berhasil', 'trx_id' => $transactionId]);

    } catch (Exception $e) {
        $conn->rollBack();
        echo json_encode(['status' => 'error', 'message' => 'Gagal Transaksi: ' . $e->getMessage()]);
    }
    exit;
}

// Jika action tidak ditemukan
echo json_encode(['status' => 'error', 'message' => 'Invalid Request']);
?>
