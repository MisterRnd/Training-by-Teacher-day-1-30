[app.py](https://github.com/user-attachments/files/35908758/app.py)
#Buat Mesin toko
import streamlit as st
st.title('Warkop Jaya Semoga')


#Simpan Data sementara
if'stok' not in st.session_state:
    st.session_state.stok = {'Kopi susu': 10, 'Kopi Tubruk': 11, 'Roti Bakar': 12}
    st.session_state.harga = {'Kopi susu': 12000, 'Kopi Tubruk': 10000,'Roti Bakar': 15000}
    st.session_state.omzet = 0

#Bagian Kasir
menu = st.selectbox('Pilih Menu', list(st.session_state.stok.keys()))
jumlah = st.number_input('Jumlah beli', min_value=1, value=1)

if st.button('Bayar'):
    if st.session_state.stok[menu] >= jumlah:
        st.session_state.stok[menu] -= jumlah
        total = st.session_state.harga[menu] * jumlah
        st.session_state.omzet += total
        st.success(f'Terjual {jumlah} {menu} (Rp{total:,})')
    else:
        st.error('Stok Tidak Cukup')

#Tampilkan Omzet
st.metric('Total omzet',f'Rp{st.session_state.omzet:,}')
st.write('**Sisa Stok:**', st.session_state.stok)




