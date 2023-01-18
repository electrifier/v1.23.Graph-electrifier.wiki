# XAML Formatting

In VisualStudio, go to `Tools -> Options -> Text Editor -> XAML -> Formatting -> Spacing`:

* Activate `Attribute Spacing -> Position each attribute on a separate line`

![VS XAML Formatting options](https://user-images.githubusercontent.com/10961499/213098044-41aff4da-a8c8-4024-9e31-bc50dd422c98.png)

This makes XAML look like this:

            <NavigationView.HeaderTemplate>
                <DataTemplate>
                    <Grid>
                        <TextBlock
                            Text="{Binding}"
                            Style="{ThemeResource TitleTextBlockStyle}" />
                    </Grid>
                </DataTemplate>
            </NavigationView.HeaderTemplate>

Thanks.

***

