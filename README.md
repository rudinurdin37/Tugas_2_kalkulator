# Tugas_2_kalkulator
while True:
    print("\n===== KALKULATOR SEDERHANA =====")
    print("1. Penjumlahan (+)")
    print("2. Pengurangan (-)")
    print("3. Perkalian (*)")
    print("4. Pembagian (/)")
    print("5. Keluar")

    pilihan = input("Pilih menu (1-5): ")

    if pilihan == "5":
        print("Terima kasih telah menggunakan kalkulator!")
        break

    if pilihan not in ["1", "2", "3", "4"]:
        print("Pilihan tidak tersedia!")
        continue

    angka1 = float(input("Masukkan angka pertama: "))
    angka2 = float(input("Masukkan angka kedua: "))

    if pilihan == "1":
        hasil = angka1 + angka2
        print("Hasil penjumlahan:", hasil)

    elif pilihan == "2":
        hasil = angka1 - angka2
        print("Hasil pengurangan:", hasil)

    elif pilihan == "3":
        hasil = angka1 * angka2
        print("Hasil perkalian:", hasil)

    elif pilihan == "4":
        if angka2 == 0:
            print("Error! Tidak bisa membagi dengan angka nol.")
        else:
            hasil = angka1 / angka2
            print("Hasil pembagian:", hasil)
