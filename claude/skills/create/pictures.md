# Pictures

ALTR does not draw. You draw with your own image tool, or the user brings a picture. ALTR gives the art style, the prompt and the place for the picture.

1. Show styles with `list_art_styles` (`pictures`: true) and let the user choose. Write the `preview_url` as well, because some apps do not show the pictures. One work keeps one style. `save_art_style` saves a style of the user's own.
2. Give the `prompt` from `make_image_prompt` to your image tool as it is. If there is a `reference_url`, use it as the reference picture.
3. Look at every picture at full size before you add it. Shoulders, elbows, wrists and hands connect. Five fingers, the right number of limbs, eyes that look the same way. If anything is wrong, draw it again. If it is still wrong after two tries, choose a simpler pose.
4. Put it in with `add_image`, using a file from this conversation or the public https address your image tool returned. If you cannot do either, call `request_upload` and give the user `page_url` so that they can choose the file in their browser.
5. If the answer says the shape does not fit, draw your own picture again. Leave a picture the user gave you as it is, and tell them which part may be cut off.

If you have no image tool, give the user the prompt and `page_url`, and leave the place empty. Do not add shapes drawn in code as a stand-in.

| slot | what | shape |
|---|---|---|
| `cover` | Cover | 3:4 |
| `character:<id>` | Portrait. Add `:smile`, `:calm`, `:sad`, `:angry`, `:shy` or `:surprise` for an expression | 3:4 |
| `scene:<id>` | Background, without people | 16:9 |
| `episode:<id>` | Key moment of an episode | 16:9 |
| `item:<id>` | One item | 1:1 |
| `image:<label>` | A picture shown during the chat | 3:4 |

- PNG, JPG or WebP. 5 MB or less is best, and 16 MB is the limit.
- No letters, logos or watermarks. Everyone is an adult and dressed.
- For more pictures of one person, use the portrait you added as the reference, so that the face and clothes match.
- A picture shown during the chat appears by its label and `when`. Write `when` with `edit_work` as one thing that will really happen in the chat, such as "the moment you take Everett's hand at the door of the banquet hall". A mood alone does not bring it up.
- To show a picture in the first scene for certain, write `{{img::label}}` on its own line just before that moment in `greeting`.
