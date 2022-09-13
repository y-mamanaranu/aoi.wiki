# Aoi package

## Submodules

## Aoi.database module


### Aoi.database.get_all_tenki_id(DATABASE_URL)
Get ID of #Tenki from database.


### Aoi.database.get_github(DATABASE_URL: str, GUILD_ID)
Get github from database.


### Aoi.database.get_icv_ict(DATABASE_URL: str, GUILD_ID: int)
Get ID of if_create_voice and if_create_text from database.


### Aoi.database.get_if_adjust(DATABASE_URL: str, GUILD_ID)
Get if_adjust from database.


### Aoi.database.get_if_level(DATABASE_URL: str, GUILD_ID: int)
Get if_level from database.


### Aoi.database.get_if_limit(DATABASE_URL: str, GUILD_ID)
Get if_limit from database.


### Aoi.database.get_if_move(DATABASE_URL: str, GUILD_ID)
Get if_move from database.


### Aoi.database.get_log_id(DATABASE_URL: str, GUILD_ID: int)
Get ID of #Log from database.


### Aoi.database.get_pending(DATABASE_URL: str, GUILD_ID)
Get pending from database.


### Aoi.database.get_pre_pro_log_fre_sen_emo_ten_lim_adj_mov_icv_ict_tt(DATABASE_URL: str, GUILD_ID: int)
Get status from database.


### Aoi.database.get_prefix(DATABASE_URL: str, GUILD_ID: int)
Get prefix from database.


### Aoi.database.get_pro_log_fre_sen_emo(DATABASE_URL: str, GUILD_ID: int)
Get ids from database.


### Aoi.database.get_profile_id(DATABASE_URL: str, GUILD_ID: int)
Get ID of #Profile from database.


### Aoi.database.get_tt_tat_tats(DATABASE_URL: str, GUILD_ID: int)
Get twitter_template, twitter_access_token and twitter_access_token_secret from database.


### Aoi.database.get_twitter_status(DATABASE_URL: str, GUILD_ID: int)
Get twitter authorize status.


### Aoi.database.init_db(DATABASE_URL)
Initialize database.


### Aoi.database.insert_ids(DATABASE_URL: str, GUILD_ID: int)
Insert new ids into database.


### Aoi.database.remove_ids(DATABASE_URL: str, GUILD_ID: int)
Remove ids from database.


### Aoi.database.update_emoji_id(DATABASE_URL: str, GUILD_ID, EMOJI_ID)
Update emoji_id in database.


### Aoi.database.update_freshman_id(DATABASE_URL: str, GUILD_ID, FRESHMAN_ID)
Update freshman_id in database.


### Aoi.database.update_github(DATABASE_URL: str, GUILD_ID: str, GITHUB: int)
Update github in database.


### Aoi.database.update_if_adjust(DATABASE_URL: str, GUILD_ID, IF_ADJUST)
Update if_adjust in database.


### Aoi.database.update_if_create_text(DATABASE_URL: str, GUILD_ID, IF_CREATE_TEXT)
Update if_create_text in database.


### Aoi.database.update_if_create_voice(DATABASE_URL: str, GUILD_ID, IF_CREATE_VOICE)
Update if_create_voice in database.


### Aoi.database.update_if_limit(DATABASE_URL: str, GUILD_ID, IF_LIMIT)
Update if_limit in database.


### Aoi.database.update_if_move(DATABASE_URL: str, GUILD_ID, IF_MOVE)
Update if_move in database.


### Aoi.database.update_log_id(DATABASE_URL: str, GUILD_ID, LOG_ID)
Update log_id in database.


### Aoi.database.update_pending(DATABASE_URL: str, GUILD_ID: str, PENDING: int)
Update pending in database.


### Aoi.database.update_prefix(DATABASE_URL: str, GUILD_ID, PREFIX)
Update prefix in database.


### Aoi.database.update_profile_id(DATABASE_URL: str, GUILD_ID, PROFILE_ID)
Update channle_id in database.


### Aoi.database.update_senior_id(DATABASE_URL: str, GUILD_ID, SENIOR_ID)
Update senior_id in database.


### Aoi.database.update_tat_tats(DATABASE_URL: str, GUILD_ID, TWITTER_ACCESS_TOKEN, TWITTER_ACCESS_TOKEN_SECRET)
Update twitter_access_token and twitter_access_token_secret in database.


### Aoi.database.update_tenki_id(DATABASE_URL: str, GUILD_ID, TENKI_ID)
Update tenki_id in database.


### Aoi.database.update_twitter_template(DATABASE_URL: str, GUILD_ID, TWITTER_TEMPLATE)
Update twitter_template in database.

## Aoi.movers module


### _class_ Aoi.movers.Movers(\*args: Any, \*\*kwargs: Any)
Bases: `Cog`


#### limit(_ = <discord.app_commands.commands.Command object_ )

#### move(_ = <discord.app_commands.commands.Command object_ )

#### need_owner(_ = <discord.app_commands.commands.Command object_ )

#### _async_ on_voice_state_update(member: Member, before: VoiceState, after: VoiceState)
Run on member join or leave voice channel.


#### shuffle(_ = <discord.app_commands.commands.Command object_ )

#### split(_ = <discord.app_commands.commands.Command object_ )

#### _async_ sub_adjust_voice(member: Member, vocie_chann: VoiceChannel, leave: bool = False)

#### _async_ sub_create_voice(member: Member, vocie_chann: VoiceChannel, if_create_text: bool, force: bool = False)

#### _async_ sub_delete_vocie(member: Member, vocie_chann: VoiceChannel, if_create_text: bool)

### _async_ Aoi.movers.setup(bot)
## Aoi.profiles module


### _class_ Aoi.profiles.Profiles(\*args: Any, \*\*kwargs: Any)
Bases: `Cog`


#### clean(_ = <discord.app_commands.commands.Command object_ )

#### detail(_ = <discord.app_commands.commands.Command object_ )

#### duplicate(_ = <discord.app_commands.commands.Command object_ )

#### last(_ = <discord.app_commands.commands.Command object_ )

#### last_me(_ = <discord.app_commands.commands.Command object_ )

#### _async_ on_raw_reaction_add(payload: RawReactionActionEvent)
Run on reaction is made.

When a member with @Senior reacts on #Profiles,
@Freshman is given to the person who sent the message.


#### profile(_ = <discord.app_commands.commands.Command object_ )

#### random(_ = <discord.app_commands.commands.Command object_ )

#### random_me(_ = <discord.app_commands.commands.Command object_ )

#### status(_ = <discord.app_commands.commands.Command object_ )

#### _async_ sub_search(interaction: Interaction, user: Optional[User] = None, channel: Optional[TextChannel] = None, filter_: Optional[str] = None, num: int = 1, url_only: bool = True, if_random: bool = False, help: bool = False)

### _async_ Aoi.profiles.setup(bot)
## Aoi.setter module


### _class_ Aoi.setter.Setter(\*args: Any, \*\*kwargs: Any)
Bases: `GroupCog`


#### adjust(_ = <discord.app_commands.commands.Command object_ )

#### create_text(_ = <discord.app_commands.commands.Command object_ )

#### create_voice(_ = <discord.app_commands.commands.Command object_ )

#### emoji(_ = <discord.app_commands.commands.Command object_ )

#### freshman(_ = <discord.app_commands.commands.Command object_ )

#### github(_ = <discord.app_commands.commands.Command object_ )

#### limit(_ = <discord.app_commands.commands.Command object_ )

#### log(_ = <discord.app_commands.commands.Command object_ )

#### move(_ = <discord.app_commands.commands.Command object_ )

#### pending(_ = <discord.app_commands.commands.Command object_ )

#### prefix(_ = <discord.app_commands.commands.Command object_ )

#### profile(_ = <discord.app_commands.commands.Command object_ )

#### senior(_ = <discord.app_commands.commands.Command object_ )

#### tenki(_ = <discord.app_commands.commands.Command object_ )

#### twitter(_ = <discord.app_commands.commands.Command object_ )

### _async_ Aoi.setter.setup(bot)
## Aoi.tenki_jp module


### _class_ Aoi.tenki_jp.Tenki_JP(\*args: Any, \*\*kwargs: Any)
Bases: `Cog`


#### _async_ get_image(interaction: Optional[Interaction] = None, select: bool = False, week: bool = False)

#### post_tenki()
A background task helper that abstracts the loop and reconnection logic for you.

The main interface to create this is through `loop()`.


#### tenki(_ = <discord.app_commands.commands.Command object_ )

### _async_ Aoi.tenki_jp.setup(bot)
## Aoi.translator module


### _class_ Aoi.translator.Translator()
Bases: `Translator`


#### _async_ translate(string: locale_str, locale: Locale, context: TranslationContext)
locale_str is the string that is requesting to be translated
locale is the target language to translate to
context is the origin of this string, eg TranslationContext.command_name, etc
This function must return a string (that's been translated), or None to signal no available translation available, and will default to the original.


### Aoi.translator.get_LANG(locale: str)
## Aoi.twitter module


### _class_ Aoi.twitter.AuthorizeApp(oauth_token)
Bases: `object`


#### app(_ = Non_ )

#### get_authorize()

#### oauth_verifier(_ = Non_ )

#### server(_ = Non_ )

### _class_ Aoi.twitter.MyWSGIRefServer(host='127.0.0.1', port=8080, \*\*options)
Bases: `ServerAdapter`


#### run(handler)

#### server(_ = Non_ )

#### stop()

### _class_ Aoi.twitter.Twitter(\*args: Any, \*\*kwargs: Any)
Bases: `Cog`


#### authtwitter(_ = <discord.app_commands.commands.Command object_ )

#### tweet(_ = <discord.app_commands.commands.Command object_ )

### Aoi.twitter.create_message(template)

### Aoi.twitter.get_east_asian_width_count(text)

### _async_ Aoi.twitter.setup(bot)
## Aoi.wiki module


### _class_ Aoi.wiki.GitHub_Wiki(repo)
Bases: `object`


#### content(\*, keyword: str, default: str = None)

#### _property_ index(_: lis_ )

#### _classmethod_ normalized(\*, keyword: str)

#### search_index(\*, keyword: str, num=3)

#### url(\*, keyword: str)

#### url_md(\*, keyword: str)

#### _property_ url_md_footer(_: st_ )

#### url_search(\*, keyword: str)

### _class_ Aoi.wiki.Wiki(\*args: Any, \*\*kwargs: Any)
Bases: `Cog`


#### wiki(_ = <discord.app_commands.commands.Command object_ )

### _async_ Aoi.wiki.setup(bot)

### Aoi.wiki.stripper_keyword(func)
## Module contents


### _class_ Aoi.Custum_Parser(prefix: str, suffix: str)
Bases: `object`


#### _classmethod_ from_string(setting: str)

#### load(text: str)
Load text as dict.

> text

>     _description_

> dict

>     _description_

> setting="<prefix>__key__<suffix>__value__"

> sample=\`\`\`<prefix>key1<suffix>value1
> <prefix>key2<suffix>value2
> <prefix>key3<suffix>value3
> <prefix>key_multiline1<suffix>value_multiline1-1
> value_multiline1-2
> value_multiline1-3
> <prefix>key_multiline2<suffix>value_multiline2-1
> value_multiline2-2
> value_multiline2-3


> ```
> ``
> ```



> ```
> `
> ```


> p = Custum_Parser.from_string(setting)
> p.load(sample)
> > {'key1': 'value1',
> >  'key2': 'value2',
> >  'key3': 'value3',
> >  'key_multiline1': 'value_multiline1-1

value_multiline1-2
value_multiline1-3',

> >  'key_multiline2': 'value_multiline2-1

value_multiline2-2
value_multiline2-3'}

> 

> ```
> ``
> ```



> ```
> `
> ```



### _class_ Aoi.SearchText(value, flags=0)
Bases: `object`


### Aoi.calc_hour(level: int)
Level n requires 2\*\*(n-1) hours.


### Aoi.calc_level(sec: int)
Level n requires 2\*\*(n-1) hours.


### Aoi.convert_channel_to_mention(profile_id: str)
Convert profile_id to mention to channel.


### Aoi.convert_mention_to_channel(mention: str)
Convert mention to channel to profile_id.


### Aoi.convert_mention_to_role(mention: str)
Convert mention to role to freshman_id.


### Aoi.convert_mention_to_user(mention: str)
Convert mention to user to user_id.


### Aoi.convert_role_to_mention(freshman_id: str)
Convert freshman_id mention to role.


### Aoi.convert_user_to_mention(user_id: str)
Convert user_id mention to user.


### Aoi.get_database_url()
Get database URL of Heroku Postgres.


### Aoi.get_delta(tzinfo: timezone = datetime.timezone(datetime.timedelta(seconds=32400), 'JST'))

### Aoi.get_token()
Get token of Discord bot.


### Aoi.get_twitter_consumer_key()
Get consumer_key of Twitter.


### Aoi.get_twitter_consumer_secret()
Get twitter_consumer_secret of Twitter.


### Aoi.has_permission(\*\*kwargs)

### Aoi.help_command()
