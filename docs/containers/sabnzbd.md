---
hide:
  - toc
title: hotio/sabnzbd
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/sabnzbd/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  

<div id="tags-table">
  <table>
    <thead>
      <tr>
        <th>Tags <span class="twemoji" title="Click Tag to Copy"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M11 9h2V7h-2m1 13c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8m0-18A10 10 0 0 0 2 12a10 10 0 0 0 10 10 10 10 0 0 0 10-10A10 10 0 0 0 12 2m-1 15h2v-6h-2z"></path></svg></span></th>
        <th>Description</th>
        <th>Commit</th>
        <th>Last Updated</th>
      </tr>
    </thead>
    <tbody id="tags-table-body">
<tr><td><div id="tag8131" onclick="CopyToClipboard('tag8131');return false;" class="tag-decoration">nightly</div><div id="tag5934" onclick="CopyToClipboard('tag5934');return false;" class="tag-decoration">nightly-eec6528</div><div id="tag30481" onclick="CopyToClipboard('tag30481');return false;" class="tag-decoration">nightly-38debe8cd506195f403b4782d4736a7fdbd38966</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/eec65287d5ac4e08491dea18d92f00cfda4131db" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/50473037844" target="_blank">2026-12-19 09:52:44</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag30612" onclick="CopyToClipboard('tag30612');return false;" class="tag-decoration">release</div><div id="tag9053" onclick="CopyToClipboard('tag9053');return false;" class="tag-decoration">release-4e657cd</div><div id="tag24197" onclick="CopyToClipboard('tag24197');return false;" class="tag-decoration">release-5.2.0</div><div id="tag20115" onclick="CopyToClipboard('tag20115');return false;" class="tag-decoration">release-v5</div><div id="tag21411" onclick="CopyToClipboard('tag21411');return false;" class="tag-decoration">release-v5.2</div><div id="tag13226" onclick="CopyToClipboard('tag13226');return false;" class="tag-decoration">release-v5.2.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/4e657cd10993ad11a576c815b50adde9faf49ecb" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/50371865984" target="_blank">2026-12-18 19:29:31</a></td></tr>
<tr><td><div id="tag222" onclick="CopyToClipboard('tag222');return false;" class="tag-decoration">testing</div><div id="tag15499" onclick="CopyToClipboard('tag15499');return false;" class="tag-decoration">testing-8a77c95</div><div id="tag16846" onclick="CopyToClipboard('tag16846');return false;" class="tag-decoration">testing-5.2.0</div><div id="tag7539" onclick="CopyToClipboard('tag7539');return false;" class="tag-decoration">testing-v5</div><div id="tag9407" onclick="CopyToClipboard('tag9407');return false;" class="tag-decoration">testing-v5.2</div><div id="tag14840" onclick="CopyToClipboard('tag14840');return false;" class="tag-decoration">testing-v5.2.0</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/8a77c956b6f00a86236198656ff6d762a5506088" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/50371866710" target="_blank">2026-12-18 19:29:32</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="sabnzbd" \
        -p 8080:8080 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e WEBUI_PORTS="8080/tcp" \ #(3)!
        -e ARGS="" \
        -e TZ="Etc/UTC" \
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/sabnzbd
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      sabnzbd:
        container_name: sabnzbd
        image: ghcr.io/hotio/sabnzbd
        ports:
          - "8080:8080"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=8080/tcp #(3)!
          - ARGS
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
