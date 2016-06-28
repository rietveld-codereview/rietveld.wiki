_Summary: upload.py usage and options._

# upload.py Usage 

[upload.py](http://codereview.appspot.com/static/upload.py) is a tool
for uploading diffs from a version control system to the codereview app.

*Usage summary:*

    upload.py [options] [-- diff_options]

Diff options are passed to the diff command of the underlying system.

*Supported version control systems:*
 * Git
 * Mercurial
 * Subversion
 * Perforce

It is important for Git/Mercurial users to specify a tree/node/branch to diff
against by using the '--rev' option.


# Options 
<dl>
<dt>-h, --help</dt>
<dd>Show this help message and exit.</dd>
<dt>-y, --assume_yes</dt>
<dd>Assume that the answer to yes/no questions is 'yes'.</dd>


</dl>

#### Logging options 
<dl>
<dt>-q, --quiet</dt>
<dd>Print errors only.</dd>
<dt>-v, --verbose</dt>
<dd>Print info level logs.</dd>
<dt>--noisy</dt>
<dd>Print all logs.</dd>
<dt>--print_diffs</dt>
<dd>Print full diffs.</dd>


</dl>

#### Review server options 
<dl>
<dt>-s SERVER, --server=SERVER</dt>
<dd>The server to upload to. The format is host[:port]. Defaults to '%default'.</dd>
<dt>-e EMAIL, --email=EMAIL</dt>
<dd>The username to use. Will prompt if omitted.</dd>
<dt>-H HOST, --host=HOST</dt>
<dd>Overrides the Host header sent with all RPCs.</dd>
<dt>--no_cookies</dt>
<dd>Do not save authentication cookies to local disk.</dd>
<dt>--account_type=TYPE</dt>
<dd>Override the default account type (defaults to '%default', valid choices are 'GOOGLE' and 'HOSTED').</dd>
<dt>--oauth2</dt>
<dd>Use OAuth 2.0 instead of a password.</dd>

</dl>

#### Issue options 
<dl>
<dt>-t TITLE, --title=TITLE</dt>
<dd>New issue subject or new patch set title</dd>
<dt>-m MESSAGE, --message=MESSAGE</dt>
<dd>New issue description or new patch set message</dd>
<dt>-F FILE, --file=FILE</dt>
<dd>Read the message above from file.</dd>
<dt>-r REVIEWERS, --reviewers=REVIEWERS</dt>
<dd>Add reviewers (comma separated email addresses).</dd>
<dt>--cc=CC</dt>
<dd>Add CC (comma separated email addresses).</dd>
<dt>--private</dt>
<dd>Make the issue restricted to reviewers and those CCed</dd>


</dl>

#### Patch options 
<dl>
<dt>-i ISSUE, --issue=ISSUE</dt>
<dd>Issue number to which to add. Defaults to new issue.</dd>
<dt>--base_url=BASE_URL</dt>
<dd>Base URL path for files (listed as "Base URL" when viewing issue).  If omitted, will be guessed automatically for SVN repos and left blank for others.</dd>
<dt>--download_base</dt>
<dd>Base files will be downloaded by the server (side-by-side diffs may not work on files with CRs).</dd>
<dt>--rev=REV</dt>
<dd>Base revision/branch/tree to diff against. Use rev1:rev2 range to review already committed changeset.</dd>
<dt>--send_mail</dt>
<dd>Send notification email to reviewers.</dd>
<dt>-p, --send_patch</dt>
<dd>Same as --send_mail, but include diff as an attachment, and prepend email subject with 'PATCH:'.</dd>
<dt>--vcs=VCS</dt>
<dd>Version control system (optional, usually upload.py already guesses the right VCS).</dd>
<dt>--emulate_svn_auto_props</dt>
<dd>Emulate Subversion's auto properties feature.</dd>


</dl>

#### Perforce-specific options (overrides P4 environment variables) 
<dl>
<dt>--p4_port=P4_PORT</dt>
<dd>Perforce server and port (optional)</dd>
<dt>--p4_changelist=P4_CHANGELIST</dt>
<dd>Perforce changelist id</dd>
<dt>--p4_client=P4_CLIENT</dt>
<dd>Perforce client/workspace</dd>
<dt>--p4_user=P4_USER</dt>
<dd>Perforce user</dd>

</dl>

#### Running upload.py from perforce GUIs 

You can right click on a perforce changelist and create a new Rietveld code review by adding a custom tool with the following settings:

Application: python Arguments: /PATH/TO/upload.py -s MY_SERVER --p4_changelist %p --p4_port $p --p4_user $u --p4_client $c Start In: empty. Check "Add to applicable context menus", "Run tool in terminal window" (or system equivalent), and "Ignore P4CONFIG files".

Replace /PATH/TO/ with the location of upload.py, and MY_SERVER with the rietveld code review server. See screenshot [here](http://alexmccarthy.net/Rietveld%20-%20P4V%20Custom%20Tool%20Settings.png).
