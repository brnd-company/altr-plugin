# Working from a link, a video or a pasted text

1. Give a link to `read_reference`. If it says it is still watching, call it again with the same address after 30 seconds. For pasted text, skip this step.
2. If you get only a title, ask the user once what happens in it, or ask them to paste the text. Do not make up a plot from a title. If they asked not to be asked, use only the subject in the title and say in your last answer that you could not see the content.
3. Decide what to keep and what to write anew.
   - Keep: the subject, the situation of the first 30 seconds, where the player stands, what is between the two, what only they know, the turn, the rules of the world, the order of the big events.
   - Write anew: names of people, families and companies, all dialogue, everything after the reference ends.
   - Do not carry over the title, the channel name or any sentence. Do not draw the face of an actor.
   - Open the first scene in the middle of the same situation as the reference, with a line of dialogue.
   - Comments, if any came, only show what people reacted to.
4. Show the user the plan and wait for the answer: the characters, the outline, what you keep and what you change, three art styles, and three to five moments you would draw. Show the address of the original moment next to it when you have one.
5. Call `create_work`. Fill in every field of `reference_plan` with what the user approved, and write "none" for what the reference does not have.
   - A story has at least 2 characters, 5 episodes, 3 endings, 5 scenes, 3 world notes and 2 pictures for the chat. Each episode has its own scene, linked with `sceneId`, one episode picture and one background.
   - A character chat has at least 3 opening scenes, counting `alternateGreetings`, 4 example exchanges, 2 world notes and 3 pictures for the chat.
   - Both say who the player is (`player` of `work`) and three things to do first (`choices` of `greetingGuide`).
   - "A story chat and a character" means two works. They share names, voices, secrets and art style, and begin at different moments.
6. Write the text, add the pictures, and call `check_work` until it says ready. If only things the user chose to leave remain, or pictures you have no tool for, say what is missing and stop. Do not change `reference_plan` just to pass the check.
7. Tell the user what you made, what you kept, what you changed, how you read the reference, what is empty, and the `studio_url`.
