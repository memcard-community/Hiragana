# Hiragana → Romaji

Bộ flashcard **bảng chữ cái Hiragana** cho app [Memcard](https://github.com/memcard-community): mặt trước là chữ hiragana, mặt sau là romaji (hệ Hepburn), kèm mẹo nhận mặt chữ và một từ ví dụ có nghĩa tiếng Việt.

Repo này là **repo nội dung** của một deck: nó chỉ chứa `deck.json` theo schema Memcard. Metadata để app duyệt và cài đặt deck nằm ở manifest trong [`memcard-library`](https://github.com/memcard-community/memcard-library).

| | |
|---|---|
| ID | `hiragana` |
| Phiên bản | 1.0.0 |
| Số thẻ | 104 |
| Thư mục | 26 (theo từng hàng) |
| Ngôn ngữ | ja → vi |
| Category | `languages` |
| License | [CC BY 4.0](LICENSE) |

## Nội dung

| Nhóm | Số thẻ | Các hàng |
|---|---|---|
| Thanh âm (seion) | 46 | あ・か・さ・た・な・は・ま・や・ら・わ + ん |
| Biến âm đục (dakuon) | 20 | が・ざ・だ・ば |
| Biến âm bán đục (handakuon) | 5 | ぱ |
| Âm ghép (yōon) | 33 | きゃ・ぎゃ・しゃ・じゃ・ちゃ・にゃ・ひゃ・びゃ・ぴゃ・みゃ・りゃ |

Âm ghép là các hàng i (き, し, ち, に, ひ, み, り và bản có dấu ゛/゜) ghép với ゃ・ゅ・ょ viết nhỏ, đọc gọn trong một nhịp.

## Cấu trúc

```
Hiragana/
├── deck.json    # Toàn bộ nội dung deck (schema_version 1.0)
├── LICENSE      # CC BY 4.0
└── README.md
```

`deck.json` gồm các khối:

- `collection` — tên, mô tả, ngôn ngữ, tác giả.
- `card_schema` — định nghĩa các trường của một thẻ.
- `folder_schema` — 26 thư mục, mỗi thư mục là một hàng (`hang-a`…`hang-wa`, `hang-ga`…`hang-pa`, `yoon-kya`…`yoon-rya`).
- `cards` — mảng 104 thẻ.
- `progress` — chỗ dành cho tiến độ học của người dùng; trong repo nội dung luôn để `include: false`.

Một thẻ trông như sau:

```json
{
  "front": "ぬ",
  "back": "nu",
  "notes": "Có vòng ở nét cuối; dễ nhầm với め.",
  "example": "ぬの (nuno) — vải",
  "folder": "hang-na",
  "tags": ["hiragana", "seion", "hang-na"]
}
```

Trong đó `front` và `back` là bắt buộc; `notes` (mẹo nhận mặt chữ), `example` (từ ví dụ + nghĩa) và `tags` là tuỳ chọn.

## Quy ước `notes` — không lộ đáp án

App hiển thị `notes` **ngay cạnh đề bài** ở quiz chiều hiragana → romaji và ở popup Ôn nhanh trước khi lật thẻ. Vì vậy `notes` chỉ được nói về hai thứ:

- **Hình dạng chữ** — số nét, chữ dễ nhầm (`Có vòng ở nét cuối; dễ nhầm với め`).
- **Mức độ hiếm gặp** — `Ít gặp.`, `Rất hiếm, chủ yếu gặp trong từ ghép.`

Mọi thứ khác đều bị loại vì suy ra được cách đọc: romaji của chính thẻ hoặc của thẻ khác; mô tả phát âm ("đọc như ô", "âm mũi"); cấu tạo chữ ("か + dấu ゛", "き + ゃ nhỏ"); cờ "cách đọc bất quy tắc"; vai trò ngữ pháp ("trợ từ tân ngữ"). Thẻ nào không còn gì an toàn để ghi thì **bỏ hẳn** trường `notes` — 53/104 thẻ (gần như toàn bộ dakuon và yōon) không có notes.

Hai chi tiết dễ bỏ sót: số đếm viết bằng chữ số (`3 nét` chứ không phải `Ba nét`, vì "ba" là cách đọc của ば), và tên thư mục dùng kana thay vì romaji (`Hàng か (か行)`) vì bạn nhìn thấy nó ngay trước khi vào học.

`example` thì được phép chứa romaji: app chỉ hiện nó ở bước "Từ mới", nơi đáp án vốn đã hiển thị sẵn. `tags` và `folder` không được render trong lúc học.

## Tags

Mỗi thẻ mang ba nhãn:

- **Bộ chữ** — `hiragana` (toàn bộ deck).
- **Nhóm âm** — `seion`, `dakuon`, `handakuon`, `yoon`.
- **Hàng** — trùng với khoá thư mục, ví dụ `hang-ka`, `hang-ga`, `yoon-sha`.

Nhờ vậy có thể học lần lượt từng hàng, học riêng phần biến âm hoặc âm ghép, hoặc trộn cả bảng chữ.

## Quy ước romaji

Deck dùng hệ **Hepburn**, nên các chữ bất quy tắc ghi là `shi`, `chi`, `tsu`, `fu`, `ji`, `sha`, `cha`, `ja` (không phải `si`, `ti`, `tu`, `hu`, `zi`, `shya`, `chya`, `jya`).

Vài trường hợp đặc biệt:

- `を` ghi là `wo (o)` — chỉ dùng làm trợ từ tân ngữ và luôn đọc là “o”.
- `ぢ`/`づ` ghi là `ji (di)`/`zu (du)` — phát âm trùng với じ/ず, hiếm gặp, chủ yếu trong từ ghép.
- `みゅ` gần như chỉ xuất hiện trong từ ngoại lai nên ví dụ được viết bằng katakana.

## Cài đặt trong app

Deck sẽ có trong Deck Library của Memcard — mở Library, tìm "Hiragana" và bấm Install. App tải `deck.json` từ repo này qua `content_url` trong manifest và verify bằng `content_sha256`.

Muốn dùng thủ công, tải trực tiếp:

```bash
curl -O https://raw.githubusercontent.com/memcard-community/Hiragana/main/deck.json
```

## License

Nội dung deck phát hành theo [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE) — bạn được tự do chia sẻ và chỉnh sửa, kể cả cho mục đích thương mại, miễn là ghi nhận nguồn.
