```
def gen_password():
    try:
        pass_len = int(length.get())
        result = []
        x = 0
        if (opt.get() == 1):
            while (not any(item in more for item in result)) or (not any(item in letters for item in result)):
                result = []
                x = 0
                for x in range(pass_len):
                    result.append(r.choice(letters+more))
        else:
            result = []
            for x in range(pass_len):
                result.append(r.choice(letters))
        result = str(result)
        pass_result = result.replace(',', '')
        pass_result = pass_result.replace('[', '')
        pass_result = pass_result.replace(']', '')
        pass_result = pass_result.replace("'", "")
        pass_result = pass_result.replace(" ", "")

        showinfo('Your Password', str(pass_result))
    except Exception as error:
        showinfo('Error', error)
```
