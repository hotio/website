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
<tr><td><div id="tag17686" onclick="CopyToClipboard('tag17686');return false;" class="tag-decoration">nightly</div><div id="tag21854" onclick="CopyToClipboard('tag21854');return false;" class="tag-decoration">nightly-7b7ea63</div><div id="tag10261" onclick="CopyToClipboard('tag10261');return false;" class="tag-decoration">nightly-79a08d6c10ba62bc39be17ddd993ed72ba1255d7</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/7b7ea63d18e40ba19542487b8187303cf68bc11e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/50371872163" target="_blank">2026-12-18 19:29:34</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag733" onclick="CopyToClipboard('tag733');return false;" class="tag-decoration">release</div><div id="tag11647" onclick="CopyToClipboard('tag11647');return false;" class="tag-decoration">release-4e657cd</div><div id="tag10407" onclick="CopyToClipboard('tag10407');return false;" class="tag-decoration">release-5.2.0</div><div id="tag31318" onclick="CopyToClipboard('tag31318');return false;" class="tag-decoration">release-v5</div><div id="tag17650" onclick="CopyToClipboard('tag17650');return false;" class="tag-decoration">release-v5.2</div><div id="tag12905" onclick="CopyToClipboard('tag12905');return false;" class="tag-decoration">release-v5.2.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/4e657cd10993ad11a576c815b50adde9faf49ecb" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/50371865984" target="_blank">2026-12-18 19:29:31</a></td></tr>
<tr><td><div id="tag17207" onclick="CopyToClipboard('tag17207');return false;" class="tag-decoration">testing</div><div id="tag9901" onclick="CopyToClipboard('tag9901');return false;" class="tag-decoration">testing-8a77c95</div><div id="tag26593" onclick="CopyToClipboard('tag26593');return false;" class="tag-decoration">testing-5.2.0</div><div id="tag15628" onclick="CopyToClipboard('tag15628');return false;" class="tag-decoration">testing-v5</div><div id="tag13545" onclick="CopyToClipboard('tag13545');return false;" class="tag-decoration">testing-v5.2</div><div id="tag2146" onclick="CopyToClipboard('tag2146');return false;" class="tag-decoration">testing-v5.2.0</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/8a77c956b6f00a86236198656ff6d762a5506088" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/50371866710" target="_blank">2026-12-18 19:29:32</a></td></tr>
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
