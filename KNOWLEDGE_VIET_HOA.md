# Tài Liệu Kỹ Thuật & Knowledge Base: Việt Hóa `羁绊1 V8.8.1.w3x`

Tài liệu này tổng hợp toàn bộ phát hiện kỹ thuật, các bẫy (pitfalls) đã gặp và cách xử lý triệt để trong quá trình Việt hóa map **Kỷ Ba 1 (羁绊1) V8.8.1** và xây dựng trang HTML hướng dẫn lên đồ offline. Có thể tái sử dụng trực tiếp làm cẩm nang khi cập nhật sang các phiên bản map mới (V8.8.2+) hoặc các map Warcraft III Trung Quốc dùng bảo vệ KKWE/X_JAPI tương tự.

---

## 1. Tổng Quan Kiến Trúc Map & Phạm Vi Việt Hóa

### Thông số map gốc (`羁绊1 V8.8.1.w3x`) & bản Việt hóa (`羁绊1 V8.8.1_VI.w3x`)
- **Dung lượng gốc**: `462.055.719 bytes` (~440 MB) → **bản Việt hóa hoàn chỉnh**: `482.172.867 bytes` (vá **11 file** trong MPQ + header `HM3W` 512 bytes)
- **Cấu trúc archive**: Header `HM3W` chuẩn + `MPQ\x1A` tại offset `0x200`
- **Tổng số file thực tế trong MPQ**: **6.183 file** (`SFileGetFileInfo(SFileMpqNumberOfFiles)`), bảo toàn nguyên vẹn `6.183 == 6.183`
- **Nền tảng gốc**: `w3i.ini` ghi `map_name = "羁绊1"`, `author_name = "冬冬"`, biên dịch bằng **KKWE (`Generator Version: 2.0.0.0`, `by Jai`)**
- **Tham chiếu phân loại `kkmap.jc`**: Đối chiếu nhị phân với `Jiban1_V8.7.9_EN.w3x` (dựa trên bản Hàn hóa `나루토 인연 8.7.9K1` của `Hado1, Pluto`: 8 file `.txt` tiếng Anh, `kkmap.jc` & `war3map.w3i` tiếng Hàn) để tách chính xác **2.359** vị trí khóa nội bộ (`KEEP_ZH`) khỏi **3.724** vị trí hiển thị (`TRANSLATE`) theo từng hàm JASS VM.

### Phân tách khả năng Việt hóa

| Hạng mục | Thực trạng kỹ thuật | Khả năng Việt hóa |
|---|---|---|
| **Dữ liệu chỉ số (`Units\*.slk`)** | 9 file `.slk` (`AbilityData`, `UnitData`, `ItemData`, v.v.) có **`0` dòng chữ Trung** | Không cần đụng (giữ nguyên 100%) |
| **Nhãn hiển thị (`Units\*Strings.txt`, `war3mapSkin.txt`, `war3mapMisc.txt`)** | **8 file `.txt` UTF-8 thuần không BOM**, chứa **20.774 dòng `Key=Value`** (**25.645 phần tử** / **15.491 chuỗi duy nhất**) | **100% Việt hóa** (`25.636` dịch + `9` `Order` giữ nguyên) |
| **Dữ liệu nhị phân lẻ (`war3map.w3a`, `war3map.w3d`)** | `w3a` có 13 chuỗi mô tả lẻ; `w3d` có 16 tên doodad | Không can thiệp để bảo toàn tuyệt đối cấu trúc nhị phân |
| **Thông tin phòng chờ (`war3map.w3i` v25 & header `HM3W`)** | `war3map.w3i` (`987` bytes gốc, `170` bytes tail cố định) + header `HM3W` `512` bytes trước `MPQ\x1A` | **100% Việt hóa an toàn** (tên map, mô tả, 11 slot người chơi, 2 phe) |
| **Script chính (`war3map.j` / `kkmap.jc`)** | `war3map.j` chỉ là stub **136 bytes**. Toàn bộ JASS thật nằm trong `kkmap.jc` (**3.934.817 bytes**, header `KKWE PLUG-IN ENCRYPT JASS!`), thực chất là **JASS VM Bytecode + UTF-8 String Pool nén Zlib (`W3G` chunked, `14.332.955` bytes sau giải nén)**, không mã hóa XOR/AES | **Việt hóa 100% phần hiển thị** (**3.724** vị trí lệnh / **1.945** chuỗi duy nhất), giữ nguyên **2.359** vị trí khóa nội bộ (`KEEP_ZH`) |
| **Lua plugin (`plugin_main.lua`, `world2scrren.lua`, hidden `path.lua` / `sky9966*.lua`)** | `plugin_main.lua` chỉ in debug console (`本地路径`, `初始化`); `path.lua` & `sky9966*.lua` ẩn khỏi `(listfile)` dùng để unlock/hook DzAPI | Không can thiệp (bảo toàn 100% từng byte) |
| **Font chữ (`war3mapImported\fonts.ttf`)** | Tồn tại trong MPQ (`14.602.860 bytes`, *Microsoft YaHei Bold*), nhưng **bị ẩn khỏi `(listfile)`** | **Thay thế được** bằng font lai Việt + Trung |

#### Chi tiết 8 file `.txt` trong phạm vi Việt hóa

| File trong MPQ | Byte gốc | Số phần tử (rows) | Ghi chú sau khi Việt hóa |
|---|---:|---:|---|
| `war3mapSkin.txt` | 1.073 | 16 | 0 chữ Trung + thêm 6 khóa font trong `[CustomSkin]` |
| `war3mapMisc.txt` | 1.046 | 5 | 0 chữ Trung |
| `Units\CampaignUnitStrings.txt` | 843.133 | 7.041 | 0 chữ Trung (đã Việt hóa `n00R:Name=Tác giả bản đồ: Đông Đông`) |
| `Units\ItemStrings.txt` | 641.676 | 4.584 | 0 chữ Trung |
| `Units\CampaignAbilityStrings.txt` | 1.693.017 | 12.867 | Giữ nguyên 9 dòng `Order` / `Orderon` / `Orderoff` |
| `Units\CommonAbilityStrings.txt` | 72.134 | 521 | 0 chữ Trung |
| `Units\ItemAbilityStrings.txt` | 9.376 | 91 | 0 chữ Trung |
| `Units\CampaignUpgradeStrings.txt` | 88.535 | 520 | 0 chữ Trung |
| **Tổng cộng** | **3.350.000+** | **25.645** | **25.636 dịch + 9 `SKIP`** |

---

## 2. Các Bẫy Kỹ Thuật Chí Mạng & Cách Xử Lý

### Bẫy 1: `(listfile)` giả → Đóng gói bằng `w2l.exe obj` làm mất 2.660 file (~220 MB)
- **Hiện tượng**: `(listfile)` gốc (223.082 bytes, 6.180 dòng) bị chèn **2.656 dòng tên giả `xjapi_recovered\*.bin`** + 3 file `.lua` không tồn tại. Ngược lại, 2.660 file thật (kể cả `war3mapImported\fonts.ttf`) lại không có tên trong `(listfile)`.
- **Hậu quả nếu dùng W3x2Lni repack**: `w2l.exe lni` chỉ đọc được **3.523 / 6.183 file** (`Lost 2660 files`). Khi chạy `w2l.exe obj`, dung lượng map tụt từ **462 MB xuống 242 MB** và lỗi `Save WTG failed - Need to set the map to the associated YDWE`.
- **Cách xử lý chuẩn**: **In-place MPQ Patching** trên **bản sao của `.w3x` gốc** bằng `w3x2lni\bin\stormlib.dll` (`SFileAddFileEx` với cờ `MPQ_FILE_COMPRESS | MPQ_FILE_REPLACEEXISTING = 0x80000200`, nén `ZLIB = 0x02`). Chỉ ghi đè đúng **11 file**: 8 file `.txt` + `war3mapImported\fonts.ttf` + `kkmap.jc` + `war3map.w3i` (sau đó cập nhật 512 bytes header `HM3W` bên ngoài MPQ).

### Bẫy 2: Tuyệt đối KHÔNG gọi `SFileCompactArchive` (và không gọi `archive:close()` của W3x2Lni)
- **Hiện tượng**: Hàm `archive:close()` trong `w3x2lni/script/ffi/stormlib.lua` tự động gọi `SFileCompactArchive(self.handle, nil, false)` trước khi đóng.
- **Hậu quả**: Khi dùng trên map thiếu `(listfile)` (như `羁绊1 V8.8.1.w3x`), `CompactArchive` sẽ phá hủy hoặc loại bỏ các block vô danh → lỗi/văng map.
- **Cách xử lý chuẩn**: Luôn đóng handle trực tiếp qua FFI:
  ```lua
  local sl = ffi.load('stormlib')
  sl.SFileCloseArchive(ar.handle)
  ar.handle = 0
  ```
  Kết quả kiểm chứng sau khi patch: mở lại MPQ cho `number_of_files() == 6183` khớp tuyệt đối; **3.511 / 3.511** file có tên không chỉnh sửa, **6.132** block non-zero không chỉnh sửa (gồm các file ẩn `path.lua`, `sky9966pmwds.lua`, `sky9966sh.lua`, `callback`, `UI\ui.fdf`, `(key)` và 2 DLL `6,7 MB` / `8,3 MB`), cùng **36 / 36** file rỗng `0`-byte trong `(listfile)` đều có `0` sai khác byte.
  - *Lưu ý hành vi StormLib (tránh báo động giả)*:
    1. Khi archive còn mở ở chế độ ghi ngay sau `SFileAddFileEx`, `ar:number_of_files()` tạm trả `6182` cho tới khi `SFileCloseArchive` flush `(listfile)` (mở lại sẽ đúng `6183`).
    2. `SFileAddFileEx` có thể dịch chỉ số `FileXXXXXXXX.xxx` của các block vô danh và tái sử dụng 3 slot rỗng `0`-byte dư trong MPQ gốc mà không làm mất bất kỳ file thật nào.
    *(Nếu mở bằng GUI Ladik's MPQEditor cũng tuyệt đối không bấm `Compact Archive`.)*

### Bẫy 3: Đường dẫn Unicode tiếng Trung trên CLI Windows
- `w2l.exe` và một số lời gọi `bee.filesystem` / `io.open` trên Windows codepage không phải tiếng Trung dễ lỗi với tên file `羁绊1 V8.8.1.w3x`.
- **Cách xử lý chuẩn**:
  - Đọc map gốc để giải nén: tạo NTFS HardLink không tốn dung lượng: `New-Item -ItemType HardLink -Path "Jiban1_V8.8.1.w3x" -Target "羁绊1 V8.8.1.w3x"`.
  - Xuất map đích qua `loc.cmd build --out Jiban1_V8.8.1_VI.w3x`, sau đó `Move-Item` đổi tên về `羁绊1 V8.8.1_VI.w3x`.
  - Với `loc.lua`, `parent_path()` của tên file tương đối (không chứa thư mục) trả về `""`, cần check `parent:string() ~= ''` trước khi gọi `fs.create_directories`.

### Bẫy 4: BOM & Quy tắc dấu phẩy `CProfile` của Warcraft III
- **BOM**:
  - File `localization/strings_master.tsv` & `glossary.tsv`: **UTF-8 CÓ BOM (`EF BB BF`)** để Excel mở trực tiếp hiển thị đúng cả tiếng Trung lẫn tiếng Việt có dấu.
  - 8 file `.txt` nhét vào MPQ: **UTF-8 KHÔNG BOM**, line ending **`\r\n`**.
- **Danh sách dấu phẩy (`Units\*Strings.txt`)**:
  - Warcraft III parser `CProfile` xem dấu phẩy `,` **ngoài ngoặc kép** là dấu phân tách giá trị theo cấp độ (Level 1, Level 2...) hoặc danh sách tên (`Propernames`, `Casterupgradetip`).
  - Nếu phần tử ban đầu có bọc `"..."` **hoặc** câu tiếng Việt sau khi dịch chứa dấu phẩy `,`, **bắt buộc bọc toàn bộ phần tử đó trong `"..."`**.
  - `CProfile` không hỗ trợ escape `\"` hay `""` bên trong chuỗi ngoặc kép → tự động đổi mọi dấu `"` bên trong thành `'` khi serialize.
  - Ngược lại, `war3mapSkin.txt` và `war3mapMisc.txt` là giá trị đơn (`is_list = false`), không tách theo dấu phẩy.
- **Môi trường scripting**: Máy Windows này chưa cài Python (`python.exe` là stub WindowsApps exit 9009). Toàn bộ CLI (`loc.lua`, `jc_tool.lua`, `batch_tool.lua`, `prepare_guide_data.lua`, `generate_html.lua`) chạy trực tiếp bằng **32-bit `w3x2lni\bin\w3x2lni-lua.exe` (Lua 5.4.4)** có sẵn `bee.filesystem`, `ffi.stormlib`, kết hợp **`C:\Windows\Microsoft.NET\Framework\v4.0.30319\clrcompression.dll`** (zlib `1.3.1`, gọi `__stdcall` qua FFI) để nén/giải nén `kkmap.jc`.
- **Cạm bẫy chuỗi dài Lua `[[...]]`**: Trong chuỗi ngoặc vuông dài `[[...\0...]]` của Lua, `\0` trở thành **2 byte** `\` + `0` thay vì byte NUL `0x00` → luôn dùng `'\0'` hoặc `string.char(0)` khi xử lý nhị phân `kkmap.jc`, `war3map.w3i`, `HM3W`.

### Bẫy 5: Các chuỗi CẤM DỊCH & Lệnh Chat trong Script
1. **9 dòng `Order` / `Orderon` / `Orderoff`** có chữ Trung trong `Units\CampaignAbilityStrings.txt` (`Aco2`, `Aco3`, `Acoa`, `Acoh`, `Amb2`, `Ambt`, `Arpm`) — đã khóa cứng `safety = LOCKED_SKIP`, `status = SKIP`.
2. **Tên định danh Frame tiếng Trung trong `map\UI\ui.fdf`** (`"投资UI按钮"`, `"转盘UI按钮"`, `"奥义UI按钮"`) và **2.359 vị trí khóa nội bộ `KEEP_ZH` trong `kkmap.jc`** (key Hashtable, tên trường DzAPI, chuỗi `config()`, và chuỗi đăng ký chat `'请作者赐死'`, `'记录回城点'`, `'记录C回城点'`) — tuyệt đối giữ nguyên văn tiếng Trung gốc. Khi nhắc lệnh chat trong thông báo cho người chơi, đặt nguyên lệnh tiếng Trung trong nháy đơn (vd: `'请作者赐死'`).
3. **`war3map.w3i` v25 & header `HM3W` & `n00R:Name`**: Đã kiểm chứng `kkmap.jc` không băm/kiểm tra `n00R:Name` (`地图作者：冬冬`) và `war3map.w3i` v25 (`987` → `1.173` bytes).
   - **`war3map.w3i` v25**: Mọi chuỗi inline kết thúc `\0` **bắt buộc `<= 255` bytes** (đã gắn assert trong `loc.lua`); phần tail danh sách random-item cuối file cố định **`170` bytes** phải giữ nguyên từng byte.
   - **Header `HM3W` (`0x000..0x1FF`)**: Chỉnh sau khi đã đóng handle MPQ bằng `r+b`; kiểm tra magic `HM3W` tại `0x000` và `MPQ\x1A` tại `0x200`, ghi `"HM3W\0\0\0\0" .. map_name .. "\0" .. flags_and_maxplayers_8bytes` (`78 DC 00 00 0A 00 00 00` ngay sau tên gốc), đệm `\0` đủ đúng `512` bytes để không chạm vào vùng dữ liệu MPQ từ `0x200` trở đi.
4. **Cơ chế dự phòng `--mode safe-tooltips`**: Tất cả dòng `Name`, `Propernames`, `Casterupgradename` (6.487 dòng) được đánh nhãn `CHECK_NAME`. Nếu cần giữ nguyên tên unit/item/skill gốc, chạy `loc.cmd build --mode safe-tooltips`.

### Bẫy 6: Kiến trúc `kkmap.jc` & 3 Giới Hạn Cứng Của `Game.dll` (`1.27.0.52240`)
- **Cơ chế nạp lúc runtime (`kkapi_local_plugin.dll` → `Game.dll`)**:
  - `kkapi_local_plugin.dll` tạm vá `ADDRESS__FILESIGNATURE` của `Game.dll` từ `"Warcraft III recorded game"` sang `"KKWE PLUG-IN ENCRYPT JASS!"`, gọi `NetGameStore::Load` (`RVA 0x2F2530`) + `CDataStoreChunked::Finalize` (`RVA 0x78B3E0`) để giải nén, khôi phục lại chữ ký, rồi gọi `JassScript::JassScript` (`RVA 0x7DB030`) + `JassScript::Load` (`RVA 0x7E4480`). Quá trình này **chạy ngay khi chọn map ở phòng chờ** (để thực thi `config()`).
- **Cấu trúc container W3G-Zlib (khớp 100% từng byte khi roundtrip: `3.934.817` bytes)**:
  - **Header 68 bytes (`1..68`, 1-based)**:
    - `1..28`: `"KKWE PLUG-IN ENCRYPT JASS!\x1A\x00"`
    - `29..32`: `<I4` `hdr_sz = 68` (`0x44`)
    - `33..36`: `<I4` `total_file_size` (`68 + #blocks_blob`)
    - `37..40`: `<I4` `hdr_ver = 1`
    - `41..44`: `<I4` `uncomp_total_len` (`#raw_stream`, `14.332.955` ở bản gốc `8.8.1`)
    - `45..48`: `<I4` `num_blocks` (`math.ceil(#raw_stream / 65535)`, `219` gốc / `220` bản Việt hóa)
    - `49..64`: metadata `'3RAW'` (`27`, `6059`, `0`) giữ nguyên từ file gốc
    - `65..68`: `<I4` `header_crc32 = crc32(hdr[1..64] .. "\0\0\0\0")` (IEEE 802.3 CRC32)
  - **Các block dữ liệu (`69..end`)**: Mỗi block đại diện **`65.535` bytes (`0xFFFF`)** chưa nén (block cuối đệm `\0` cho đủ `65.535` bytes), nén qua **32-bit `clrcompression.dll` (zlib `1.3.1`, `deflateInit2_(zs, 1, 8, 15, 8, 0, "1.3.1", 56)`, `Z_SYNC_FLUSH = 2`)** tạo framing `78 01 ... 00 00 FF FF`:
    - `pos..pos+1`: `<I2` `clen` (`#comp`, phải `<= 65.535`)
    - `pos+2..pos+3`: `<I2` `ulen = 0xFFFF`
    - `pos+4..pos+7`: `<I4` `fold16(crc32(bhdr4 .. "\0\0\0\0")) | (fold16(crc32(comp)) << 16)` với `fold16(c) = (c ~ (c >> 16)) & 0xFFFF`
    - `pos+8..pos+7+clen`: payload `comp`
- **Cấu trúc luồng JASS VM sau giải nén**:
  - `[1..4]`: `<I4` `w0 = #raw_stream - 4`
  - `[5..8]`: `<I4` `w1` (`3.446.592` ở `8.8.1` → `w1 * 4 = 13.786.368` bytes = `1.723.296` lệnh 8-byte `<BBBBI4` `{r3, r2, r1, op, arg}`)
  - `[bc_end+1..bc_end+4]`: `<I4` `scount = #strs + 1` (ID `0` là `null`)
  - `[bc_end+5..end]`: `#strs` chuỗi UTF-8 kết thúc bằng `\0` (`19.134` gốc → `19.143` bản Việt hóa)
  - Các opcode quan trọng: `0x03 FUNCTION`, `0x04 ENDFUNCTION`, `0x09 TYPE`, `0x0C` với `r2 == 6` (`LITERAL string`, `arg = 0` là `null`, `arg = 2544` là `""`). Đã xác minh **`0`** opcode ký hiệu nào tham chiếu tới chuỗi chữ Hán.
- **3 Bất biến bắt buộc của `Game.dll` (`JassScript::Load`)**:
  1. **Giới hạn độ dài `<= 1.023` bytes/chuỗi**: `JassScript::Load` đọc String Pool qua `CDataStore::GetString(char buf[1024], 0x400)` (`RVA 0x04DCB0`). Nếu **bất kỳ** chuỗi nào `>= 1.024` bytes (chưa tính `\0`), `CDataStore` đặt lỗi EOF vĩnh viễn (`m_pos = m_size + 1`) và bỏ đọc toàn bộ phần còn lại của bảng chuỗi → gây **crash `0xC0000005` ngay lúc nạp map tại `Game.dll+0x7E04B6`** khi `pc = 0` (`op = 0x09 TYPE`, `EDX = 0x443B = 17.467` = `"handle"`) đọc ngoài mảng `RCString` (từng gặp ở `J0055` = `1.062` bytes, đã rút xuống `969` bytes và khóa cứng `MAX_JC_STR_BYTES = 1023` trong `verify-shard`, `validate` và post-build check của `jc_tool.lua`).
  2. **Cấm trùng lặp chuỗi (`DUPES == 0`)**: Tại `RVA 0x7E4535`, `JassScript::Load` tra `RCString HashTable::Find(buf)` trước khi lưu từng ID `1..scount-1`. Nếu chuỗi trùng với bất kỳ ID nào đã nạp trước đó, engine bỏ qua không ghi con trỏ vào `array[sid]` → để lại `NULL` và crash dereference `0x00000014` khi trigger nạp ID đó. `jc_tool.lua build` dùng bảng `used_str_to_sid` trên toàn bộ String Pool để đảm bảo tuyệt đối `0` trùng lặp (bản cuối: `19.143` chuỗi duy nhất, `DUPES = 0`, `max_bytes = 969`, `in_place = 1.910`, `appended = 9`, `patched_pcs = 85`).
  3. **Chia Shared String ID & override theo ngữ cảnh**: Có `37` ID chuỗi tiếng Trung (vd: `神器`, `中忍`, `上忍`, `影级`, `暗部`, `晴`, `雨`, `雪`, `风`, `暂无`, `第`, `日`, ...) được dùng chung bởi cả `KEEP_ZH` và `TRANSLATE` hoặc cần dịch khác nhau theo ngữ cảnh (`69` site override cho `"第"` + `页/波/层/阶段/轮/名/次`, và `"日"` trong `ShowDataByTime` vs `InitArray`). Tuyệt đối **không ghi đè tại chỗ** các ID này — giữ nguyên chuỗi Trung ở ID gốc và chỉ vá 4 byte `arg` tại offset `pc * 8 + 5` của lệnh `TRANSLATE`.

---

## 3. Kiến Trúc Font Chữ Lai (Tiếng Việt + Tiếng Trung)

### Vì sao bắt buộc dùng Font lai?
- **Font gốc** (`war3mapImported\fonts.ttf`, 14,6 MB — *Microsoft YaHei Bold*): Kiểm tra bảng `cmap` cho thấy **thiếu toàn bộ tiếng Việt mở rộng** (`U+01B0 ư`, `U+1EA1 ạ`, `U+1EAF ắ`, `U+1EC7 ệ`, `U+1ED9 ộ` đều `false`).
- **Font tiếng Việt thông thường** (Arial/Tahoma/Roboto): Nếu dùng sẽ khiến các chữ Trung còn lại có chủ đích (lệnh chat `'请作者赐死'`, `'记录回城点'`, `'记录C回城点'`, đáp án đồng âm quiz `(冬冬)`/`(东东)`, tên tác giả `Đông Đông (冬冬)`, và bất kỳ chuỗi `KEEP_ZH` nào lỡ hiển thị) bị biến thành ô vuông `□`.
- **Yêu cầu engine Warcraft III**:
  - Phải là **file TrueType `.ttf` đơn lẻ** (magic header `00 01 00 00`, dùng bảng outline `glyf`).
  - Không dùng `.ttc` (`ttcf` — Windows `msyhbd.ttc`) hay OpenType CFF (`OTTO`).

### Giải pháp đang áp dụng
- **Font**: **`Sarasa UI SC Regular`** (`SarasaUiSC-Regular.ttf`, `OS/2 usWeightClass = 400`, `24.049.996 bytes`), lấy từ release [Sarasa-Gothic v1.0.44](https://github.com/be5invis/Sarasa-Gothic/releases) (`SarasaUiSC-TTF-1.0.44.7z`, giải nén bằng `bsdtar` `tar.exe` có sẵn trên Windows).
- Kiểm tra `cmap` (cả subtable format 4 & 12): **17/17** ký tự kiểm thử (`á ă Đ đ Ơ ơ Ư ư ạ ắ ệ ộ ỹ` + `中 羁 绊 忍`) đều đạt `true`.
- **Đường dẫn nạp**: `localization/fonts/fonts.ttf` → chèn đè vào `war3mapImported\fonts.ttf` (tự khớp luôn khai báo `FrameFont` trong `UI\UI.fdf`).
- **Bind toàn bộ UI trong `war3mapSkin.txt` (`[CustomSkin]`)**:
  ```ini
  ChatFont=war3mapImported\fonts.ttf
  EscMenuTextFont=war3mapImported\fonts.ttf
  InfoPanelTextFont=war3mapImported\fonts.ttf
  MasterFont=war3mapImported\fonts.ttf
  MessageFont=war3mapImported\fonts.ttf
  TextTagFont=war3mapImported\fonts.ttf
  ```
- *(Ghi chú thẩm mỹ)*: Ban đầu test `SarasaUiSC-Bold.ttf` hơi đậm nên đã chuyển sang `Regular` (400). Nếu muốn ở mức trung gian, gói `SarasaUiSC-TTF-1.0.44.7z` có sẵn `SarasaUiSC-SemiBold.ttf`.

---

## 4. Quy Trình Dịch Hàng Loạt Tối Ưu & Các Lỗi Thực Chiến Đã Gặp

### Giảm khối lượng dịch từ 25.645 → 9.150 đơn vị dịch (không mất chữ)
1. **Phân tách lossless + Deduplication (`dedup_id`)**: `25.645` dòng → `15.491` chuỗi gốc duy nhất.
2. **Phân loại `scope` bằng dữ liệu WC3 gốc (`w3x2lni\data\zhCN-1.24.4\mpq\`)**:
   - `CUSTOM`: `15.768` dòng (`11.107` chuỗi duy nhất của map Naruto).
   - `CUSTOM_INHERITED_VANILLA`: `5.366` dòng (chuỗi WC3 gốc trên object đã sửa).
   - `VANILLA_UNUSED`: `4.511` dòng (object melee gốc chưa sửa).
   - *(Đợt này đã dịch phủ 100% cả 3 nhóm → `0` dòng `TODO`.)*
3. **Auto-Wrappers (`wrappers.tsv`, 4.657 `dedup_id` / 6.653 dòng)**: Tự sinh các chuỗi công thức lặp từ dòng `Name` đã dịch (`购买→Mua `, `学习→Học `, `训练→Huấn luyện `, `建造→Xây dựng `, `升级到→Nâng cấp lên `, `研究→Nghiên cứu `, `复活→Hồi sinh `, `召唤→Triệu hồi `, hậu tố phím tắt `(|cffffcc00Q|r)`, và `[|cffffcc00Cấp %d|r]` / `[|cffffcc00Cấp 1..10|r]`).
   - *Lưu ý chuỗi wrapper bắc cầu*: Có trường hợp `wrapper -> wrapper` (ví dụ `ACwe:Tip` trỏ tới `ACwe:Name` vốn cũng là wrapper `召唤海元素`), nên hàm `assemble` giải lặp tối đa 10 vòng cho đến khi hết `unresolved`.
4. **Number-Skeleton Templates (`{N1}`, `{N2}`...)**: Gom các mô tả nhiều cấp chỉ khác con số thành 1 mẫu dịch duy nhất (ví dụ 10 cấp tăng dần sát thương), còn mục chỉ xuất hiện 1 lần giữ nguyên số gốc.

### Lỗi sentinel trong `templatize()` (bài học quan trọng!)
- **Bug từng gặp**: Thay thế tạm `|cXXXXXXXX` và `%d` bằng `\1<số>\2`, sau đó chạy `gsub('%d+%.?%d*', ...)` → regex số nuốt luôn `<số>` bên trong `\1<số>\2` biến mã màu thành `\1{N1}\2` (ảnh hưởng 258 dòng!).
- **Cách sửa triệt để**: Mã hóa chỉ số sentinel bằng **chữ cái `A..Z`** (`\1A\2`, `\1B\2`, ... `\1ZZ\2` qua hàm `idx_to_alpha` / `alpha_to_idx`) để regex số không bao giờ đụng trúng.

### Quy tắc Validator & Lỗi gốc có sẵn trong map Trung Quốc
- **Bỏ qua literal `%%`**: Bản gốc `R08755` có tác giả gõ nhầm `10~100%%`; `extract_printf_tokens` bỏ qua `%%` và chỉ so khớp specifier thật `%([0-9]*%.?[0-9]*[diufsxX])`.
- **So sánh lỗi thẻ màu `inv_dst > inv_src`**: Bản gốc `R11469` bị lỗi thiếu 1 ký tự hex `|cffffcc0P|r` (đã sửa thành `|cffffcc00P|r`).
- **6 warnings cuối cùng trên 25.636 dòng (`0 errors`)**: Đều là các chỗ sửa lại typo thẻ màu bị thiếu `|c` hoặc thiếu `|r` trong bản gốc Trung Quốc (`R05917`, `R05920`, `R11469`, `R12452`, `R13407`, `R17523`).

### Quy trình dịch 5 shard `kkmap.jc` (`jc_tool.lua`)
- **Mã hóa TSV một dòng an toàn**: Chuyển `\r` → `<CR>`, `\n` → `<LF>`, `\t` → `<TAB>`, chuỗi rỗng → `<EMPTY>` trong `jc_sites.tsv`, `jc_strings.tsv`, và `work/jc_in|jc_out/shard_01..05.tsv`, sau đó giải mã ngược khi build `kkmap.jc`.
- **Chia shard & kiểm tra tự động**: `1.945` chuỗi động duy nhất chia đều theo dung lượng byte thành **5 shard** (`267`, `457`, `373`, `375`, `473` dòng, ~68 KB/shard). Mỗi shard phải vượt qua `jc_tool.lua verify-shard XX` (đủ ID, hợp lệ UTF-8, `<= 1.023` bytes, cân bằng mã màu & `<CR>`/`<LF>`, không sót chữ Hán ngoài danh sách whitelist lệnh chat/quiz).
- **Đồng nhất thuật ngữ ghép câu**: Chuẩn hóa các tên vai trò `酱油` → `Tương Du`, `咔拉咪`/`咔了咪`/`咔啦咪`/`卡拉米` → `Kalami`, `酱咔` → `Tương Ca`; định dạng lại `ShowDataByTime` (`YYYY-MM-DD HH:MM:SS  Chủ Nhật`..`Thứ Bảy`) qua override riêng cho `S0012` (`"日"` → `" "`).

### Lưu ý khi chạy song song nhiều subagent dịch
- Mỗi shard được cân tải tối đa **< 43 KB / < 435 dòng** để subagent đọc trọn 1 lần không bị cắt, ghi tách `_a.tsv` và `_b.tsv` tránh cắt output, và tự chạy `verify-shard XX` đến khi ra `SHARD XX OK`.
- **Kinh nghiệm quota**: Không nên bắn đồng thời 11 subagent liên tiếp 2 đợt vì dễ chạm `RESOURCE_EXHAUSTED (429)`; nên chạy từng cụm nhỏ **4–5 subagent/đợt**.

---

## 5. Kỹ Thuật Giải Mã Icon `.blp` & Xây Dựng HTML Guide Offline

### Giải mã 350/350 icon custom `BLP1` JPEG (`comp == 0`) bằng .NET WIC
- **Ghép luồng JPEG chuẩn**:
  - Header BLP1: `magic='BLP1'`, `compression` (offset 4, `<I4`), `alpha_bits` (8), `w` (12), `h` (16), `off0` (28), `sz0` (92), `jpeg_header_size` (156).
  - Byte JPEG hoàn chỉnh = `data[160 .. 160+jhsz]` nối với `data[off0 .. off0+sz0]`.
- **Chuyển đổi màu chuẩn trên PowerShell / `.NET PresentationCore`**:
  - WIC `JpegBitmapDecoder` (`PreservePixelFormat`, `OnLoad`) trả JPEG 4 kênh không có APP14 dưới dạng `PixelFormats.Cmyk32` với giá trị bị đảo `255 - x`.
  - **Công thức chuẩn (đã kiểm chứng trên icon nhân vật & trang bị)**: đảo từng byte `px[i] = 255 - px[i]`, sau đó tạo `BitmapSource` với **`PixelFormats.Bgra32`** (thứ tự 4 kênh chính xác là `B, G, R, A`).
  - *Lưu ý cú pháp PowerShell*: `PixelFormats` nằm ở namespace `System.Windows.Media.PixelFormats` (KHÔNG phải `System.Windows.Media.Imaging.PixelFormats`).
- **Tải 211 icon chuẩn Warcraft III (`ReplaceableTextures\CommandButtons\*.blp`)**:
  - Tải từ mirror `https://raw.githubusercontent.com/w3champions/launcher/master/src/assets/images/hotkeys/icons/classic/<ten_thuong>.png` (fallback cắt tiền tố `pas`/`dis`/`atc` → `btn`).
  - Kiểm tra chữ ký PNG `89 50 4E 47` trước khi giữ lại (tổng hợp được **561 icon PNG 64×64** hợp lệ trong `guide/icons/`, 30 icon không có trên mirror tự dùng fallback badge ký tự trong HTML).
- **Nhúng dữ liệu JSON offline (`file://`)**:
  - Không dùng `fetch('guide_data.json')` vì trình duyệt chặn CORS khi mở trực tiếp `file://`.
  - Nhúng thẳng JSON vào `<script>`, **bắt buộc escape `</` thành `<\/`** để nội dung tooltip không cắt đứt thẻ `</script>`.
  - Với màu chữ WC3 `|cAARRGGBB`: bỏ 2 byte alpha `AA`, đổi `000000` → `#e6ecf5` và `808080` → `#9fb0c8` để dễ đọc trên nền tối.

---

## 6. Cấu Trúc Thư Mục & Sổ Tay Lệnh CLI

```text
VietHoaNCD881/
├── 羁绊1 V8.8.1.w3x                 # Map gốc (KHÔNG sửa trực tiếp)
├── 羁绊1 V8.8.1_VI.w3x              # Map Việt hóa 100% (.txt + kkmap.jc + war3map.w3i + HM3W + font)
├── index.html                       # Trang hướng dẫn lên đồ & tra cứu offline
├── KNOWLEDGE_VIET_HOA.md            # Tài liệu này
├── w3x2lni/                         # W3x2Lni v2.7.3 (w3x2lni-lua.exe + stormlib.dll)
├── Jiban1_V8.8.1_lni/               # Bản giải nén LNI tham khảo (chỉ có 3.523 file; dùng đọc table/*.ini)
├── localization/
│   ├── strings_master.tsv           # Nguồn dữ liệu 8 file .txt (UTF-8 BOM, 25.645 dòng)
│   ├── jc_sites.tsv                 # Danh sách 6.083 vị trí lệnh chuỗi trong kkmap.jc (KEEP_ZH / TRANSLATE)
│   ├── jc_strings.tsv               # Bảng 1.945 chuỗi động duy nhất trong kkmap.jc
│   ├── glossary.tsv                 # Bảng 63 thuật ngữ cốt lõi
│   ├── loc.cmd / loc.lua            # CLI quản lý .txt, war3map.w3i, HM3W & build .w3x
│   ├── jc_tool.lua                  # CLI giải nén/xuất/kiểm chứng/đóng gói kkmap.jc (W3G-zlib + Bytecode)
│   ├── fonts/fonts.ttf              # Font lai Sarasa UI SC Regular (24 MB)
│   ├── raw_txt/                     # 8 file .txt nguyên bản từ MPQ gốc
│   ├── build_txt/                   # 8 file .txt + war3map.w3i đã áp bản dịch
│   ├── build_jc/kkmap.jc            # File kkmap.jc đã Việt hóa sẵn sàng nhúng vào MPQ
│   ├── patches/pilot_step1.tsv      # Bản vá đợt pilot (246 dòng REVIEWED)
│   ├── work/                        # batch_tool.lua, shard .txt (01..22), jc_in/ & jc_out/ (01..05)
│   └── README.md                    # Hướng dẫn thao tác trên strings_master.tsv
└── guide/
    ├── prepare_guide_data.lua       # Trích dữ liệu shop/item + BLP1 từ MPQ
    ├── extract_icons.ps1            # Decode BLP→PNG + tải icon chuẩn WC3
    ├── generate_html.lua            # Tạo file index.html offline
    ├── guide_data.json              # Dữ liệu JSON trung gian (1.041 item, 39 shop)
    └── icons/                       # 627 icon PNG 64×64
```

### Các lệnh CLI thường dùng

```bat
:: 1. Quản lý bản dịch 8 file .txt
localization\loc.cmd sync
localization\loc.cmd validate
localization\loc.cmd stats
localization\loc.cmd verify-roundtrip

:: 2. Quản lý & đóng gói bản dịch script động kkmap.jc
w3x2lni\bin\w3x2lni-lua.exe localization\jc_tool.lua verify-roundtrip
w3x2lni\bin\w3x2lni-lua.exe localization\jc_tool.lua export
w3x2lni\bin\w3x2lni-lua.exe localization\jc_tool.lua verify-shard 01
w3x2lni\bin\w3x2lni-lua.exe localization\jc_tool.lua assemble
w3x2lni\bin\w3x2lni-lua.exe localization\jc_tool.lua validate
w3x2lni\bin\w3x2lni-lua.exe localization\jc_tool.lua build

:: 3. Đóng gói map Việt hóa đầy đủ (nhúng 8 .txt + fonts.ttf + kkmap.jc + war3map.w3i + HM3W)
localization\loc.cmd build --mode full --out Jiban1_V8.8.1_VI.w3x
powershell -Command "Move-Item -LiteralPath 'Jiban1_V8.8.1_VI.w3x' -Destination '羁绊1 V8.8.1_VI.w3x' -Force"

:: 4. Đóng gói chế độ chỉ dịch mô tả & HUD (giữ nguyên tên unit/item/skill)
localization\loc.cmd build --mode safe-tooltips --out Jiban1_V8.8.1_VI_safe.w3x

:: 5. Tái tạo lại index.html hướng dẫn lên đồ sau khi sửa bản dịch
w3x2lni\bin\w3x2lni-lua.exe guide\prepare_guide_data.lua
powershell -ExecutionPolicy Bypass -File guide\extract_icons.ps1
w3x2lni\bin\w3x2lni-lua.exe guide\generate_html.lua
```

### Quy trình nâng cấp nhanh khi tác giả ra bản mới (vd: V8.8.2+)
1. Sao lưu `localization\strings_master.tsv` & `localization\jc_strings.tsv` cũ và lưu map mới vào thư mục gốc.
2. Kiểm tra nhanh xem bản mới vẫn dùng cấu trúc 8 file `.txt` + `kkmap.jc` (nếu có `.lua`/`.slk` mới chứa chữ Trung thì kiểm tra thêm).
3. **Nâng cấp 8 file `.txt`**: Chạy `loc.cmd export --force --map <hardlink_map_moi.w3x>` để trích xuất `strings_master.tsv` và `raw_txt/` mới, sau đó viết đoạn Lua ngắn ánh xạ `zh_source -> vi_target` từ bản cũ sang bản mới (tái sử dụng **>95%** bản dịch) và chạy `loc.cmd sync` + `loc.cmd validate`.
4. **Nâng cấp `kkmap.jc`**: Chạy `jc_tool.lua verify-roundtrip --map <map_moi.w3x>`, rồi `jc_tool.lua export --map <map_moi.w3x> --ref-map "羁绊1 V8.8.1_VI.w3x"` (dùng chính bản Việt hóa V8.8.1 làm tham chiếu `KEEP_ZH` vs `TRANSLATE` + từ điển `zh_encoded -> vi_encoded` từ `jc_strings.tsv` cũ để tự động điền toàn bộ câu trùng khớp), chỉ dịch nốt số ít câu mới thêm vào, rồi chạy `jc_tool.lua assemble` → `validate` → `build`.
5. **Đóng gói & kiểm chứng**: Chạy `loc.cmd build --mode full` → kiểm tra `number_of_files()` khớp bản gốc mới, `0` sai khác byte trên các file không sửa, và kiểm tra CRC32 + `KEEP_ZH` trong `kkmap.jc`.
6. Nếu muốn cập nhật `index.html` cho bản mới: giải nén LNI tạm để cập nhật `table\item.ini` và `table\unit.ini` (chứa `goldcost` và `Sellitems`), rồi chạy lại 3 script trong `guide/`.

---

## 7. Chỉnh Sửa Thông Số Gameplay & Ghi Chú Script Ẩn (`sky9966`)

### Case study: `h04Z` — *Căn Cứ Bất Tử 50 Giây* (bán tại `hcas` *Căn Cứ Liên Minh*)
Vật phẩm này thực chất là **đơn vị bán trong cửa hàng** (`Sellunits = "h04Z,hpea"` trên `[hcas]` trong `table\unit.ini`), không phải item trong `item.ini`. Map không có `war3map.w3u` nên toàn bộ thông số cửa hàng lấy từ `Units\UnitBalance.slk`, còn thời gian bất tử nằm trong bytecode `kkmap.jc`.

1. **Cooldown hồi kho & giá mua (`Units\UnitBalance.slk`, hàng `1709`)**:
   - `C;X1;Y1709;K"h04Z"` (`unitBalanceID`)
   - `C;X14;K20000` (`goldcost` = `20.000` vàng)
   - `C;X45;K1` (`stockMax` = `1`)
   - `C;X46;K300` (`stockRegen` = `300` giây mặc định; `stockStart` `X47` không khai báo = `0`).
   - Không có trigger nào trong `kkmap.jc` gọi `RemoveUnitFromStockBJ`/`AddUnitToStockBJ` lên `h04Z` (`Trig_Dmb003Actions` chỉ tác động `u00K`).
   - **Đã áp dụng riêng trên `羁绊1 V8.8.1_VI.w3x`:** đổi `C;X46;K300` → `C;X46;K150` (`stockRegen = 150`s), giữ nguyên map gốc `羁绊1 V8.8.1.w3x` (`300`s).
   - **Cách vá an toàn:** đọc/sửa `Units\UnitBalance.slk` (đảm bảo chỉ đúng dòng `C;X46;K...` trong khoảng `;Y1709;`..`;Y1710;`), ghi đè in-place vào MPQ bằng `stormlib.dll` (`MPQ_FILE_COMPRESS | MPQ_FILE_REPLACEEXISTING = 0x80000200`, ZLIB `0x02`) và đóng trực tiếp bằng `SFileCloseArchive` (**không** gọi `SFileCompactArchive`). Kết quả kiểm chứng sau vá: `6.183 == 6.183` file MPQ, header `HM3W` khớp, `3.525/3.525` file có tên + file ẩn `0` sai khác byte, `SLK` giữ nguyên `730.477` bytes với đúng 2 byte khác (`"30" → "15"` tại offset `610747..610748`).
   - **Lưu ý bảo trì:** `loc.cmd build` chỉ vá bộ file Việt hóa từ map gốc; nếu build lại `羁绊1 V8.8.1_VI.w3x` từ đầu thì cần áp lại bước vá `Units\UnitBalance.slk`. Khi chơi LAN/online, mọi người phải dùng cùng file `.w3x`.

2. **Thời gian bất tử thực tế (`kkmap.jc` bytecode — `Trig_Jidi2_____________uActions`)**:
   - Trigger `InitTrig_Jidi2_____________u` lắng nghe `EVENT_UNIT_SELL` trên `gg_unit_hcas_0007`, điều kiện `Trig_Jidi2_____________uConditions` (`PC 453250..453262`) kiểm tra `GetUnitTypeId(GetSoldUnit()) == 'h04Z'` (`0x6830345A`).
   - Nhánh độ khó so sánh `udg_DMB_zfc[2] == STR[10070]` (`"|cffffcc00高手|r"` ở bản gốc, `"|cffffcc00Cao Thủ|r"` ở bản Việt hóa — cùng dùng `STR[10070]` với chỗ gán `PC 228146` nên an toàn):
     - **Chế độ Cao Thủ:** `PC 453294` → `LITERAL INT=40` (`0x00000028`) gán `udg_Wudi_zs[1] = 40`.
     - **Chế độ thường:** `PC 453332` → `LITERAL INT=50` (`0x00000032`) gán `udg_Wudi_zs[1] = 50`.
   - Timer `udg_Dmb_jsq[0]` chạy lặp mỗi `1.0`s (`Trig_Dmb001Actions`, `PC 235293`), `Trig_Dmb002Actions` trừ `udg_Wudi_zs[1]` đi `1` mỗi giây và gọi `SetUnitInvulnerable(gg_unit_hcas_0007, false)` khi về `0`. Lưu ý dùng phép gán `=` (không cộng dồn).
   - Muốn đổi thời gian bất tử chỉ cần sửa 4-byte `arg` tại `PC 453294` / `PC 453332` (offset `pc * 8 + 5` trong vùng bytecode sau giải nén), nén lại `kkmap.jc` bằng W3G-zlib + CRC32 (như `jc_tool.lua`) và vá in-place. Thông báo trong game tự lấy số từ `udg_Wudi_zs[1]` qua `I2S(...)`.
   - *(Lưu ý)* `Trig_Jidi3___________________uActions` (`50`s) và `Trig_xjuqing8/9` (`+= 15`s) là sự kiện cốt truyện riêng, độc lập với `h04Z`. Nếu sửa trực tiếp `localization\build_jc\kkmap.jc`, chạy `jc_tool.lua build` sẽ ghi đè nên nên lưu thành script vá riêng.

### Giải mã các file Lua ẩn `sky9966*` (plugin mod của tác giả `sky9966` / `ou99.com`)
Các file này ẩn khỏi `(listfile)` và được giữ **nguyên byte 100%** ở cả bản gốc lẫn bản Việt hóa (`plugin_main.lua` = `438` B, `path.lua` = `8.342` B, `sky9966pmwds.lua` = `55.010` B, `sky9966sh.lua` = `20.821` B, `sky9966bj.lua` = `249.789` B). Chuỗi `STR[8350] = "exec-lua:plugin_main"` vẫn còn nguyên trong `kkmap.jc` của bản Việt hóa.

- **`plugin_main.lua`** gọi `pcall(require, 'path')`.
- **`path.lua`** (mã hóa hex):
  - Nạp `sky9966pmwds` rồi `sky9966sh`.
  - Hook/giả lập hàng loạt hàm `DzAPI_Map_*` và `RequestExtra*Data` (mở khóa cấp map `99`, giả lập tên guild, mở toàn bộ mall item/server value, hiện sẵn các unit `O02E`, `O02F`, `E099`, `E0DA`, `E0DB`, `O02O` và đặt `udg_Year = 3000`).
- **`sky9966pmwds.lua`** (obfuscated Caesar-hex + code rác, ghi nguồn *偶久网 `www.ou99.com`, tác giả `sky9966`*): bộ lệnh **cheat/test map đơn** (chủ yếu cho host/single-player):
  - Dịch chuyển/blink: `-ps`/`-psp`, `-ms`/`-msp`, `-as`/`-asp`, `-yjs`/`-yjsp`.
  - Tài nguyên/tiện ích: `-jb` (thêm vàng), `-mc` (thêm gỗ), `-kqt`/`-quantu` (mở sương mù/bản đồ sáng), `-qlwp` (dọn item trên bản đồ), `++`/`--` (chỉnh camera).
  - Buff/chế độ giải trí: `-sdsx`/`-sdsxgb` (bật/tắt giết quái tăng chỉ số ngẫu nhiên + chữ nổi), `-ylms` (chế độ giải trí reset CD kỹ năng tướng chính mỗi `11` giây).
- **`sky9966sh.lua`** (obfuscated Caesar-hex): hai lệnh phụ:
  - **`9966`** (dùng 1 lần): cộng **`+9999`** vào `udg_Sl_zs_005` (Thủ Nhà), `udg_Fb_jf` (Phó Bản), `udg_Tanbao_cishu` (Tầm Bảo), `udg_HZT_JF` (Huyễn Tháp), `udg_Mijuan_JF` (Bí Quyển) cho các người chơi có tướng `udg_Y_Xiong[1..10]`.
  - **`-sh`**: bật chế độ giảm sát thương lên căn cứ `hcas` (`1751343475` = `'hcas'`) xuống chỉ còn `2.0` (từ Hero) hoặc `1.0` (từ đơn vị khác) qua `EXSetEventDamage`.
- **Vì sao có thể thấy không chạy:** cả 5 file đều giống hệt byte giữa bản gốc và bản Việt hóa nên không phải do bước dịch làm hỏng. Chúng chỉ chạy khi launcher/engine thực thi được `exec-lua:plugin_main` (KKWE/X_JAPI, có hỗ trợ `jass.japi`/`jass.hook`/`EXSetEventDamage`) và riêng `sky9966pmwds` nhắm tới chế độ chơi đơn/host.
