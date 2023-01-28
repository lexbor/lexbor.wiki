1. Open [utils/lexbor/css/names.py](https://github.com/lexbor/lexbor/blob/master/utils/lexbor/css/names.py) for edit.

2. Find `styles` variable at the top of the file and add a new property there.

If the property has constant values, then add them to the "values" field.
For example, see how the `display` property is added. Look [display specification](https://drafts.csswg.org/css-display-3/#the-display-properties).

3. From the directory `/utils/lexbor/css/` run the file. Yes, I will gather my strength and change the script so that it can run from anywhere.

4. The script will update constants and lookup tables in `.h` and `.c` source files.

5. In the [source/lexbor/css/property.h](https://github.com/lexbor/lexbor/blob/master/source/lexbor/css/property.h) file, we add a structure for the new property.

6. In the [source/lexbor/css/property.h](https://github.com/lexbor/lexbor/blob/master/source/lexbor/css/property.h) file, we add functions (declare) for the new property.

Template:

```C
LXB_API void *
lxb_css_property_<name>_create(lxb_css_memory_t *memory);

LXB_API void *
lxb_css_property_<name>_destroy(lxb_css_memory_t *memory,
                                void *style, bool self_destroy);
LXB_API lxb_status_t
lxb_css_property_<name>_serialize(const void *style,
                                  lexbor_serialize_cb_f cb, void *ctx);
```

7. In the [source/lexbor/css/property.c](https://github.com/lexbor/lexbor/blob/master/source/lexbor/css/property.c) file, we add functions (handlers) for the new property.

```C
void *
lxb_css_property_<name>_create(lxb_css_memory_t *memory)
{
    return lexbor_mraw_calloc(memory->mraw, sizeof(lxb_css_property_<name>_t));
}

void *
lxb_css_property_<name>_destroy(lxb_css_memory_t *memory,
                                void *property, bool self_destroy)
{
    return lxb_css_property__undef_destroy(memory, property, self_destroy);
}

lxb_status_t
lxb_css_property_<name>_serialize(const void *property,
                                  lexbor_serialize_cb_f cb, void *ctx)
{
    return LXB_STATUS_OK;
}
```

8. In the [source/lexbor/css/property/state.h](https://github.com/lexbor/lexbor/blob/master/source/lexbor/css/property/state.h) file, we add functions (declare) for parsing the new property.

```C
LXB_API bool
lxb_css_property_<name>_display(lxb_css_parser_t *parser,
                                const lxb_css_syntax_token_t *token, void *ctx);
```

9. In the [source/lexbor/css/property/state.c](https://github.com/lexbor/lexbor/blob/master/source/lexbor/css/property/state.c) file, we add functions (handlers) for parsing the new property.

```C
bool
lxb_css_property_state_height(lxb_css_parser_t *parser,
                              const lxb_css_syntax_token_t *token, void *ctx)
{
    lxb_css_rule_<name>_t *<name> = ctx;

    /*
     * Drop all tokens for this handler.
     *
     * while (token != NULL && token->type != LXB_CSS_SYNTAX_TOKEN__TERMINATED) {
     *     lxb_css_syntax_parser_consume(parser);
     *     token = lxb_css_syntax_parser_token(parser);
     * }
     */

    return lxb_css_parser_success(parser);
}
```

10. And finally, we add the most important thing — tests.

Everything is simple here, we generate tests according to the grammar of the added property.

11. Open [utils/lexbor/css/grammar.txt](https://github.com/lexbor/lexbor/blob/master/utils/lexbor/css/grammar.txt) for edit.

12. Before `<declarations> = 1` add auxiliary declarations for which tests should not be formed.

13. After `<declarations> = 1` add the grammar of the new property.

14. Compile the `lexbor` library with `-DLEXBOR_BUILD_UTILS=ON -DLEXBOR_BUILD_TESTS=ON`

```cmake
cmake <path_to_lexbor> -DLEXBOR_BUILD_UTILS=ON -DLEXBOR_BUILD_TESTS=ON
make -j
```

15. In the build directory (in root of build) run `grammar` programm.

```bash
mkdir tests
./grammar <path_to_lexbor>/utils/lexbor/css/grammar.txt ./tests
```

16. Find your `<property_name>.ton` in `tests` directory and copy this file to the [test/files/lexbor/css/declarations](https://github.com/lexbor/lexbor/tree/master/test/files/lexbor/css/declarations) directory.

17. In the build directory run tests for lexbor `make test`.

18. Done.

P.S.: In any unclear situation, see how other properties are implemented or create an issue.